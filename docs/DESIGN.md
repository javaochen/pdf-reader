# 设计与实测

[← 返回 README](../README.md) ｜ [使用说明](USAGE.md)

面向的读者：想改代码、或者想知道"为什么这么设计、数据如何"的人。

## 目录

- [定位与取舍](#定位与取舍)
- [代码结构](#代码结构)
- [实现要点](#实现要点)
- [实测数据](#实测数据)
- [测试](#测试)
- [打包发布](#打包发布)
- [重新生成 README 截图](#重新生成-readme-截图)
- [已知限制与可做的改进](#已知限制与可做的改进)
- [本地集成](#本地集成)

---

## 定位与取舍

场景是**啃扫描版数学书**（实测库里 12 本数学书全部无文本层、0 字/页，所以文本搜索/复制/OCR 类功能
在这些书上没有意义）。由此确定三件事：

1. **截取只做横线**（两条水平线 + 整行宽度）。矩形框选交给 PixPin 这类外部工具，
   内置模式专做它们做不到的：原生分辨率无损输出、跨页拼接、不受屏幕缩放/DPI 影响。
2. **阅读姿态以"适合宽度 + 平移"为主**。这些书的页面框常按 72 DPI 从扫描像素尺寸建立
   （例如 3171×4204 pt），fit 缩放只有 0.19，整页适配后根本看不清字。
3. **不能靠文本层定位**，因此能力集中在目录书签、页码与图像质量上。

## 代码结构

按职责拆成 6 个同目录模块，`reader.py` 只负责启动并重新导出公开名字：

| 文件 | 内容 |
|---|---|
| `app_config.py` | 配置层：`load_config` / `_cfg` / `_cfg_bool` / `_cfg_int` / `default_downloads_dir` / `resolve_notes_path`，全部常量，以及 Windows 运行库兼容处理 |
| `imaging.py` | 图像算法：`rgb_to_gray`、`content_row_col_hits`、`find_content_bbox_arr`、`estimate_background_level`、`adaptive_white_threshold`、`qimage_to_rgb_array`、`invert_qimage`、`safe_crop_box` |
| `stores.py` | 持久化：`HistoryStore`（最后页码）、`RecentStore`（最近打开）、`CaptureStore`（截取暂存：文件 + 索引 + 缩略图） |
| `ui_panels.py` | 对话框：`ShortcutListDialog`、`HelpDialog`、`BookmarkCopyDialog`、`QuickSwitchDialog`、`JumpPageDialog`、`CommandDialog`；侧栏：`BookmarkPanel`、`NotesPanel`（速记，自动落盘）、`CapturePanel`（暂存缩略图） |
| `viewer.py` | 阅读区：`CropOverlay`（截取/遮挡覆盖层）、`_PrefetchTask`（QRunnable，只产出 QImage）、`PdfViewer`（渲染 + 缓存 + 截取） |
| `main_window.py` | 主窗口：标签页（每个标签页一个 `PdfViewer`，`self.viewer` 指向当前页）、快捷键/命令注册、状态落盘 |

依赖方向是单向的：`app_config` ← `imaging` / `stores` ← `ui_panels` / `viewer` ← `main_window` ← `reader`。

关键约定：

- **内容框（去白边）只有一个来源**：`PdfViewer._content_box_pt()` 用低倍探测算出、以页面坐标缓存，
  显示、fit 缩放、无损截取共用；标记状态则只有 `CropOverlay` 一份（viewer 侧是 property 代理）。
- **每页可以按需算内容框**，不依赖"该页被显示过"。
- **后台预取的缓存键必须按目标页自己的缩放算**，否则键对不上、预取白做。
- **屏幕坐标换算只有一份**：`PdfViewer.display_pixmap_rect_in_viewport()` + `display_source_rect()`，
  截取覆盖层与选字层都走它（曾经两处各算一遍，迟早不一致）。

## 实现要点

| 机制 | 说明 |
|---|---|
| 内容框缓存 | 每页用约 50 万像素的低倍探测算出内容框（页面坐标）并缓存；显示、适应页面缩放、无损截取共用同一份，未显示过的页也能按需算出 |
| 适应页面 | 由内容尺寸闭式求解缩放，一次渲染到位（旧实现"渲染→量尺寸→再修正"每次翻页要 3 次整页栅格化） |
| 截取 | 只渲染目标区域（PyMuPDF clip）；跨页截取的中转页按需算内容框 |
| 内容框检测 | 灰度按 256 行分块 + 行列投影，峰值临时量 7.6 MB 而非整图 104 MB；不做降采样（实测 min 池化为了不漏细线要遍历全图，比精确计算更慢）；行/列内容占比阈值滤掉扫描墨点；背景阈值按纸面底色自适应（灰底扫描件才可能真正去白边） |
| 截取分辨率 | 目标 300 DPI，但按该页内嵌图的像素/点比例封顶（留 1.5 px/pt 下限）。扫描件页面框常按 72 DPI 由像素尺寸建立，固定 300 DPI 等于插值放大 4.17 倍 |
| 后台预取 | 显示完当前页就把前后各一页交给 worker 线程渲染（QImage 可跨线程，QPixmap 回主线程；MuPDF 访问用锁串行化） |
| 视图模式 | 适合页面 / 适合宽度 / 手动；页面大于视口时把标签最小尺寸抬到页面尺寸，滚动条范围才正确（见"已知限制"） |
| 反色显示 | 在显示路径的**缩放下采样之后**做 `QImage.invertPixels(InvertRgb)`（处理像素最少；反色与缩放可交换，结果一致）。反色标记进页面缓存键与预取键，否则切换配色会命中另一种配色的旧缓存；`exact=True`（无损截取）路径永不反色，内容框探测也走原始像素 |
| 页面缓存 | 条目数 + 总字节数双重上限（默认 256 MB），截取产生的高分辨率位图不进缓存 |
| 防抖 | 滚轮缩放、窗口尺寸变化合并为一次渲染；阅读进度落盘合并为一次写入 |
| 速记落盘 | 停止输入 800 ms 后写盘（`NOTES_SAVE_DEBOUNCE_MS`），关窗 `flush()` 兜底；写盘走"临时文件 + `os.replace`"原子替换，崩溃不会把笔记截成半截；载入限 2 MB、写失败在面板状态行标红而不是静默 |
| 截取暂存 | 截取成功后另存一份到 `captures/`（原图 + 缩略图 + 索引 JSON）；文件名只用时间戳与随机后缀，书名/页码进索引；超出条数或字节上限从最旧删；载入时跳过缺失文件并清扫孤儿缩略图 |
| 上限保护 | 单次跨页截取最多 50 页、输出最多 2 亿像素，超限直接提示而不是拼出 GB 级位图 |
| 标签页 | 一个标签页一个 `PdfViewer`：文档、页码、缩放、截取状态天然隔离，`self.viewer` 只作为"当前标签页"指针由 `_on_tab_changed` 统一同步。切走的标签立即释放页面缓存与屏幕上那张位图（只清 QLabel 的位图、不动标签尺寸，滚动位置才不会跳回顶部），文档与内容框缓存保留，切回来重渲染但不重算白边。上限 `MAX_TABS`（默认 8）；标题按 `TAB_TITLE_MAX_PX`（200px）中间省略，长书名不撑满页签栏 |
| 命令面板 | 动作表只有一个来源：`SKEY`（有键位）+ `EXTRA_COMMANDS`（无键位）；`get_command_actions()` 按回调去重，重复时优先保留带键位的那条，所以同一个功能不会出现两次。面板支持名称/说明/快捷键三处匹配、空格分词、↑↓ 选择、回车执行。入口除 `Ctrl+P` 外还有标签栏右上角的小按钮；面板是非模态的，`CommandDialog` 在 `showEvent` 安装应用级事件过滤器，鼠标按在面板矩形外或收到自身 `WindowDeactivate` 时 `reject()`，`hideEvent` 卸载过滤器 |
| 导出子 PDF | `PdfViewer.export_pages()` 用 `insert_pdf(from_page, to_page)` 生成新文档；写盘先落到同目录 `.part` 再 `os.replace`，失败不留半截文件、不破坏已有同名文件；拒绝覆盖正在阅读的原文件（Windows 上原文件句柄被 MuPDF 占用） |
| 图标与任务栏 | 启动时在 `QApplication` 之前调用 `SetCurrentProcessExplicitAppUserModelID`：不设置时 Windows 按 `pythonw.exe` 猜应用身份，偶发显示 Python 默认图标或分组错乱。窗口图标在 `MainWindow` 构造时就加载 `assets/reader.ico`，不依赖入口是否再设一次 |
| 置顶书单 | `reader_config.json` 的 `pinned_pdfs` 保存绝对路径列表；启动时按顺序开成标签页（跳过不存在文件、超过 `max_tabs` 只开前 N 本），全不可用时退回"关键字/目录第一本"旧逻辑。写回只改这一个键，先写临时文件再 `os.replace`；配置损坏或顶层非对象时拒绝写入，避免覆盖用户手写的其他配置 |

## 实测数据

### 已移除：整页 OCR（为什么）

曾经做过"每页可拖选文字"：独立 OCR 子进程 + 按页 SQLite 缓存 + 透明选字层，52 项测试。
**已整体移除**，原因是实测它解决不了扫描数学书的核心问题：

- 公式基本不可用：`arcsin(αV1 - y? arcsin + arcsin`（原文 `arcsin x + arcsin y = arcsin(…)`）；
- 正文可用但符号/标点有错（`§3.6`→`$3.6`、上下标丢失）；
- 整本书逐页识别（2.3–3.7 s/页）对"全书"不划算；用户已有别的 OCR。

公式仍走「截取 → 问 AI」。区域识别（框选一块再识别）也需要数学专用识别器，
本地候选（Pix2Text/Texify）因模型下载与依赖冲突**未验证**，暂不引入。

## 测试

十一套无头回归测试，**不需要显示器**（自动用 Qt `offscreen` 平台），共 344 项。
测试会把 PDF 目录、状态目录、速记文件与截取暂存都指向包内临时目录，不会扫描或写入用户的真实数据。

```bash
python tests/test_crop_loop.py         # 截取模式循环 + 跳页后仍可用（34 项）
python tests/test_capture_autocrop.py  # 截取/自动裁剪/缓存/防抖/上限（29 项）
python tests/test_math_reading.py      # 原生分辨率/抗噪阈值/预取/视图模式（24 项）
python tests/test_invert.py            # 反色只影响显示、不污染截取（23 项）
python tests/test_notes.py             # 速记自动落盘/防抖/右侧栏开关（25 项）
python tests/test_captures.py          # 截取暂存：落盘/索引/清理/面板交互（36 项）
python tests/test_tabs.py              # 标签页：独立状态/标签内换书/缓存释放/上限/标题省略/图标（65 项）
python tests/test_commands.py          # 命令面板：动作去重/搜索/键盘执行/外侧收起（34 项）
python tests/test_export.py            # 导出页码范围：内容/非法范围/路径/覆盖确认（36 项）
python tests/test_pinned.py            # 置顶书单：启动顺序/缺失/上限/写回配置（26 项）
python tests/test_nav.py               # 书签相对导航（12 例）
```

截取暂存那套用临时目录 + 真实 QPixmap，秒级完成，不依赖任何模型。

一条环境限制：Qt 只在**窗口处于激活状态**时派发 `WindowShortcut` 快捷键，而离屏平台 +
`WA_DontShowOnScreen` 的窗口永远不是 active（实测 `isActiveWindow()` 恒为 False，
所有 Ctrl 类快捷键都不派发）。因此涉及快捷键的断言直接驱动对应 `QShortcut` 的
`activated` 信号，验证"已注册 + 接到了正确回调"，而不是依赖平台派发。

另一条环境限制（2026-10 实测）：测试脚本必须**先 `import app_config`、再 `import fitz`/`PySide6`**。
顺序反了会在创建 `QApplication` 时直接 access violation（`0xC0000005`，无 traceback）——
PyMuPDF 2.x 导入时要加载 onnxruntime，依赖 shiboken6 自带的更新版 MSVC 运行库，
而补 DLL 搜索路径的正是 `app_config`。八套测试与截图脚本都按这个顺序写。

另外，模块拆分后常量住在各自模块里（`viewer.PAGE_CACHE_MAX_BYTES`、
`main_window.INITIAL_PAGE` 等）；测试要临时改预算/上限，必须改**那个模块的属性**，
改 `reader.XXX` 只是改了 reader 里的同名引用，判定逻辑读不到。

建议**逐套顺序执行**而不是并发跑：`test_capture_autocrop` 会做 300 DPI 级别的图像比对，
峰值内存约 300 MB；`test_math_reading` 会构造大页面样例（约 280 MB）。

覆盖的关键不变量：

- clip 局部渲染与"整页渲染再裁剪"**逐像素一致**（要求边界落在像素网格上）
- 分块投影内容框与旧实现**逐位一致**；自适应阈值只在灰底页收紧（纯白页结果不变）；抗噪不误伤正文
- 截取分辨率不超过原生，且**估算与渲染用同一缩放**（不会误拦合法截取）
- 冷页翻页栅格化 ≤2 次；截取不写入页面缓存；滚轮缩放只在防抖后渲染一次
- 预取结果在缓存清空后不回填；回到已渲染页不额外栅格化
- 适合宽度铺满视口；**标签长到页面尺寸、可滚动范围覆盖整页、滚到底页面底部可达**；非法标记不会让绘制崩溃
- 跳页后覆盖层重新拿到键盘焦点；换页清空残留预览线；焦点在别处时回车仍能确认分割线
- 速记：防抖到期才落盘、`flush()`（关窗）不丢未落盘的改动、位置标记自成一行、超大文件截断载入、
  写入失败不抛异常且状态可见、不留 `.tmp` 残留
- 反色：显示路径确实换色（白纸↔黑块互换）、关掉后逐像素恢复原样（缓存键含反色）、
  **无损截取与精确渲染路径永远是原始白底黑字**、内容框探测仍按原始像素工作、
  预取结果与当前配色一致且键里带反色标记、状态栏标出反色
- 标签页：每个页签的书/页码/缩放互不干扰（同一本书开两个也分得清）、`Ctrl+O` 只换当前页签的文件、
  新页签失败不残留空标签、超出 `MAX_TABS` 被拒、切走的页签位图缓存与显示位图都释放而页码与文档保留、
  切回来自动重渲染且滚动位置不丢、关闭最后一个页签只清空、`F5` 只清掉文件已消失的页签、
  `Ctrl+T/W/Tab/Shift+Tab` 与 `Alt+1…9` 已注册且指向正确的页签、长书名的标签标题按像素中间省略且保留页码
- 命令面板：动作表按回调去重（同一功能不会出现两条）、保留带键位的那条、按名称/说明/快捷键搜索、
  空格分词、↑↓ 选择、回车执行、无匹配时占位项不可执行

## 打包发布

```bash
pip install pyinstaller
pyinstaller --noconfirm --windowed --name PDF阅读器 --icon assets/reader.ico ^
  --add-data "assets/reader.ico;assets" reader.py
```

打包后 `dist/PDF阅读器/` 即为可分发产物；`reader_config.json` 放在可执行文件同级目录即可生效。
图标缺失时自动回退到 Qt 默认图标，不影响运行。

## 重新生成 README 截图

```bash
python tools/make_screenshots.py        # 输出到 docs/screenshots/
```

脚本会现场生成一本原创排版的样例书，用**系统真实中文字体**渲染页面，再截图真实界面：

- **不能用 `QT_QPA_PLATFORM=offscreen`**：该平台拿不到系统中文字体，界面文字会渲染成方框；
  脚本改用系统默认平台 + `WA_DontShowOnScreen`，字体正常且窗口不上屏（不会打扰你）
- 样例书页面用 Qt 画成图片再嵌进 PDF，比 PyMuPDF 内置宋体的字距自然，也更像真实扫描件

## 已知限制与可做的改进

- `Ctrl+O`（快速切换）与 `Ctrl+0`（适合页面）在字体里容易看混，可考虑换键位
- 无文本层，因此没有搜索/选中复制；有文本层的数字版 PDF 也尚未利用 `get_text`
- 书签面板不支持输入过滤；几百上千条目录的书只能滚动查找
- 速记目前是**单文件 + 纯 markdown 源码**（不渲染公式、不按书拆分）：这是刻意的第一步，
  先用起来看是否真的在用，再决定要不要多文件（按书/按章）与公式渲染
- 截取暂存没有搜索/标签，只有时间倒序的缩略图列表（够用再说）
- 反色是**纯反色**（`255−x`），没有做"降白 / 护眼暖色 / 可调对比度"这类更温和的夜间方案：
  灰底扫描件反色后对比度会偏高，若需要可以再加一档"只压白、不翻黑"的降白模式
- `windows` 引擎的中文需要后处理、数字标点仍会错，且只在 Windows 可用
- 连续滚动（长图模式）、**并排双栏对照**（现在只能用标签页切换对照，不能同屏放两本书）、
  笔记导出到现在都没有，只有页码级进度

## 本地集成

若把本包放在某个上层目录中，可由该目录的 `launcher.py` 统一查看/暂停/重启
（`launcher.py` 里把 `pdf_reader/reader.py` 登记为目标脚本）。
`_backup/` 是改造前的时间戳备份，已被 gitignore，可以随时删除。
