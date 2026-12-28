# Miuix 组件目录

Miuix 组件按模块与包组织。以下为全量组件清单，含所属模块/包、用途与官方文档链接。包名根为：

- `top.yukonga.miuix.kmp.basic` — 脚手架、导航、布局与交互控件（`miuix-ui`）
- `top.yukonga.miuix.kmp.overlay` — 页面内浮层，需在 `Scaffold` 中（`miuix-ui`）
- `top.yukonga.miuix.kmp.window` — 窗口级浮层，不依赖 `Scaffold`（`miuix-ui`）
- `top.yukonga.miuix.kmp.preference` — 设置行（`miuix-preference`）
- `top.yukonga.miuix.kmp.menu` — 动作菜单（`miuix-preference`）
- `top.yukonga.miuix.kmp.glass` — 玻璃组件（`miuix-glass`）

> 各组件具体 import 语句、参数与默认值以 IDE 补全 / Dokka API 文档为准，官方文档 URL 如下。

文档根：`https://compose-miuix-ui.github.io/miuix/zh_CN/components/`

## 1. miuix-ui — basic（页面布局与控件）

| 组件 | 用途 | 文档路径 |
|---|---|---|
| `Scaffold` | 应用基础布局，弹层宿主（`MiuixPopupHost`） | `basic/scaffold` |
| `Surface` | 基础容器 / 背景 | `basic/surface` |
| `TopAppBar` | 顶部导航栏（支持大标题折叠） | `basic/topappbar` |
| `SmallTopAppBar` | 小标题顶部栏 | `basic/topappbar` |
| `NavigationBar` + `NavigationBarItem` | 底部导航 | `basic/navigationbar` |
| `NavigationRail` | 侧边导航（大屏） | `basic/navigationrail` |
| `TabRow` | 水平标签页切换 | `basic/tabrow` |
| `BreadcrumbBar` | 面包屑导航 | `basic/breadcrumbbar` |
| `Card` | 信息容器 / 分组 | `basic/card` |
| `BasicComponent` | 通用基础组件（自定义组件基座） | `basic/basiccomponent` |
| `Button` / `TextButton` | 按钮（主/次/文本） | `basic/button` |
| `IconButton` | 图标按钮 | `basic/iconbutton` |
| `Text` | 文字展示 | `basic/text` |
| `SmallTitle` | 小型标题 | `basic/smalltitle` |
| `TextField` | 文本输入 | `basic/textfield` |
| `Switch` | 开关 | `basic/switch` |
| `Checkbox` | 复选 | `basic/checkbox` |
| `RadioButton` | 单选 | `basic/radiobutton` |
| `Slider` | 滑块 | `basic/slider` |
| `NumberPicker` | 垂直滚动数字选择器 | `basic/numberpicker` |
| `ProgressIndicator` | 进度/加载 | `basic/progressindicator` |
| `Snackbar` + `SnackbarHost` | 底部临时提示 | `basic/snackbar` |
| `Tooltip` | 悬停/长按提示标签 | `basic/tooltip` |
| `Badge` | 状态圆点 / 未读数 | `basic/badge` |
| `Icon` | 图标展示 | `basic/icon` |
| `FloatingActionButton` | 悬浮操作按钮 | `basic/floatingactionbutton` |
| `FloatingToolbar` | 悬浮工具栏 | `basic/floatingtoolbar` |
| `Divider` / `HorizontalDivider` / `VerticalDivider` | 分隔线 | `basic/divider` |
| `PullToRefresh` | 下拉刷新 | `basic/pulltorefresh` |
| `SearchBar` | 搜索输入框 | `basic/searchbar` |
| `ColorPalette` | 网格调色盘（含透明度） | `basic/colorpalette` |
| `ColorPicker` | 颜色选择控件 | `basic/colorpicker` |

## 2. miuix-ui — overlay / window（浮层）

`Overlay*` 必须在 `Scaffold` 内使用（由其 `MiuixPopupHost` 承载）；`Window*` 在窗口层显示，不依赖 Scaffold。选择时按“宿主与层级需求”判断，而非当作两个不同模块。

| Overlay 组件 | Window 对应 | 用途 | 文档路径 |
|---|---|---|---|
| `OverlayDialog` | `WindowDialog` | 对话框 | `basic/overlaydialog` / `basic/windowdialog` |
| `OverlayBottomSheet` | `WindowBottomSheet` | 底部抽屉 | `basic/overlaybottomsheet` / `basic/windowbottomsheet` |
| `OverlayListPopup` | `WindowListPopup` | 列表弹窗 | `basic/overlaylistpopup` / `basic/windowlistpopup` |
| `OverlayCascadingListPopup` | `WindowCascadingListPopup` | 二级级联列表弹窗 | `basic/overlaycascadinglistpopup` / `basic/windowcascadinglistpopup` |

## 3. miuix-preference（设置项与菜单）

设置行组件基于 `BasicComponent`。

### 设置行（`top.yukonga.miuix.kmp.preference`）

| 组件 | 用途 | 文档路径 |
|---|---|---|
| `ArrowPreference` | 带箭头可点击行 | `extended/arrowpreference` |
| `SwitchPreference` | 开关设置行 | `extended/switchpreference` |
| `CheckboxPreference` | 复选设置行 | `extended/checkboxpreference` |
| `RadioButtonPreference` | 单选设置行 | `extended/radiobuttonpreference` |
| `SliderPreference` | 滑块设置行 | `extended/sliderpreference` |
| `RangeSliderPreference` | 范围滑块设置行 | `extended/rangesliderpreference` |
| `OverlayDropdownPreference` | 下拉单选（需 Scaffold） | `extended/overlaydropdownpreference` |
| `OverlaySpinnerPreference` | 高级选择器（需 Scaffold） | `extended/overlayspinnerpreference` |
| `WindowDropdownPreference` | 窗口级下拉单选 | `extended/windowdropdownpreference` |
| `WindowSpinnerPreference` | 窗口级高级选择器 | `extended/windowspinnerpreference` |

### 动作菜单（`top.yukonga.miuix.kmp.menu`）

| 组件 | 用途 | 文档路径 |
|---|---|---|
| `OverlayDropdownMenu` | 动作菜单（需 Scaffold） | `extended/overlaydropdownmenu` |
| `OverlayIconDropdownMenu` | 基于 IconButton 的动作菜单（需 Scaffold） | `extended/overlayicondropdownmenu` |
| `OverlayIconCascadingDropdownMenu` | 二级级联动作菜单（需 Scaffold） | `extended/overlayiconcascadingdropdownmenu` |
| `WindowDropdownMenu` | 窗口级动作菜单 | `extended/windowdropdownmenu` |
| `WindowIconDropdownMenu` | 窗口级图标动作菜单 | `extended/windowicondropdownmenu` |
| `WindowIconCascadingDropdownMenu` | 窗口级二级级联动作菜单 | `extended/windowiconcascadingdropdownmenu` |

## 4. miuix-glass（玻璃组件）

玻璃质感组件（OS4 glass material）。使用要点：

- 按钮、顶栏、底栏、标签栏可直接用于页面布局。
- 弹窗菜单需要整页 `BoxScope`。
- `GlassDialog`、`GlassBottomSheet`、`GlassDropdownPreference` 需要 `Scaffold`。
- 背景采样不能包含玻璃表面自身（详见官方 Glass 文档）。

| 组件 | 用途 | 文档路径 |
|---|---|---|
| `GlassIconButton` | 圆形玻璃图标按钮 | `glass/glassiconbutton` |
| `GlassFloatingActionButton` | 玻璃悬浮按钮 | `glass/glassfloatingactionbutton` |
| `GlassFloatingToolbar` | 悬浮玻璃工具栏 | `glass/glassfloatingtoolbar` |
| `GlassTopAppBar` | 可折叠玻璃顶栏 | `glass/glasstopappbar` |
| `GlassActionBar` | 悬浮玻璃操作栏 | `glass/glassnavigationbar` |
| `GlassNavigationBar` | 悬浮玻璃导航栏 | `glass/glassnavigationbar` |
| `GlassNavigationRail` | 玻璃侧边栏（宽屏） | `glass/glassnavigationrail` |
| `GlassSearchOverlay` | 液态玻璃搜索浮层 | `glass/glasssearchoverlay` |
| `GlassTabRow` | 胶囊玻璃标签栏 | `glass/glasstabrow` |
| `GlassTransformPopup` | 从按钮变换展开的菜单 | `glass/glasstransformpopup` |
| `GlassPopup` | 锚定式玻璃菜单 | `glass/glasspopup` |
| `GlassSecondaryPopup` | 二级级联玻璃菜单 | `glass/glasssecondarypopup` |
| `GlassDropdownPopup` | 玻璃下拉弹窗 | `glass/glassdropdownpopup` |
| `GlassDropdownPreference` | 玻璃下拉设置行 | `glass/glassdropdownpreference` |
| `GlassDialog` + `GlassDialogButton` | 玻璃对话框 | `glass/glassdialog` |
| `GlassBottomSheet` | 玻璃底部抽屉 | `glass/glassbottomsheet` |
| `GlassCard` | 玻璃表面内容卡片 | `glass/glasscard` |

## 5. 图标

图标使用 `miuix-icons-symbol` 模块的 `MiuixIcons`（可变 Symbol 图标），示例：`MiuixIcons.Back`、`MiuixIcons.More`、`MiuixIcons.Add`、`MiuixIcons.Info`、`MiuixIcons.Favorites`、`MiuixIcons.Settings`、`MiuixIcons.VerticalSplit`。可变字重图标通过 `MiuixIcons.Symbol` 提供。完整图标名以 IDE 补全为准。
