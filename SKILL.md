---
name: miuix-android-ui
description: 使用 Miuix（小米 HyperOS 设计风格的 Compose Multiplatform 组件库）构建规范、美观的安卓 / Compose 界面。当用户开发安卓程序、Jetpack Compose 或 Compose Multiplatform 应用，要求"小米 / HyperOS 风格"界面，或需要查询 / 使用 Miuix 组件（Scaffold、TopAppBar、NavigationBar、Button、TextField、Switch、Card、Preference、Dialog、Glass 等）时使用。涵盖依赖引入、MiuixTheme 主题、组件选型与标准页面范式，帮助避免混用 Material 组件、硬编码颜色以及错误使用 Overlay/Window 弹层。
---

# Miuix 安卓界面开发规范

Miuix 是严格还原 Xiaomi HyperOS 视觉与交互的 Compose Multiplatform 组件库，使用方式类似 Compose Material，但组件、主题令牌与弹层体系是独立的。构建界面时应**优先使用 Miuix 组件与 Miuix 主题令牌**，而非 Material 组件，才能得到原生小米质感。

## 硬性规则（务必遵守）

1. **根容器**：每个页面以 `Scaffold` 作为最外层布局容器。
2. **弹层宿主**：`Overlay*` 组件（`OverlayDialog`、`OverlayListPopup`、`OverlayBottomSheet`、`OverlayDropdownPreference` 等）**必须放在 `Scaffold` 内**，由 `Scaffold` 的 `MiuixPopupHost` 承载；`Window*` 变体不依赖 Scaffold。不要把 Overlay 弹层写在 Scaffold 之外。
3. **主题令牌**：颜色一律用 `MiuixTheme.colorScheme.*`，文字一律用 `MiuixTheme.textStyles.*`；**不要硬编码 `Color(0xFF...)`**，也不要用 Material 的 `MaterialTheme.colorScheme`。
4. **图标**：用 `MiuixIcons.*`（来自 `miuix-icons-symbol` 模块），不要自造或混用 Material Icons。
5. **不混用 Material3**：不要同时使用 `androidx.compose.material3` 的 Button/TextField/TopAppBar 等；布局与列表用 Compose 基础库（`Row`、`Column`、`Box`、`LazyColumn`、`Modifier`）。
6. **选型与范式**：按需查阅 `references/components.md`（全量组件目录）与 `references/patterns.md`（标准页面范式与设计规范）。

## 1. 引入依赖

Android Compose 项目（每个模块坐标加 `-android` 后缀）：

```kotlin
dependencies {
    implementation("top.yukonga.miuix.kmp:miuix-ui-android:<version>")
    implementation("top.yukonga.miuix.kmp:miuix-preference-android:<version>") // 设置项，传递引入 miuix-ui
    implementation("top.yukonga.miuix.kmp:miuix-icons-symbol-android:<version>") // 图标
    implementation("top.yukonga.miuix.kmp:miuix-glass-android:<version>") // 玻璃组件，minSdk 24
}
```

Compose Multiplatform 项目（`commonMain`，不带平台后缀）：

```kotlin
kotlin {
    sourceSets {
        commonMain.dependencies {
            implementation("top.yukonga.miuix.kmp:miuix-ui:<version>")
            implementation("top.yukonga.miuix.kmp:miuix-preference:<version>")
            implementation("top.yukonga.miuix.kmp:miuix-icons-symbol:<version>")
            implementation("top.yukonga.miuix.kmp:miuix-glass:<version>")
        }
    }
}
```

模块说明：

| 模块 | 用途 | 备注 |
|---|---|---|
| `miuix-ui` | 核心组件（basic / overlay / window） | 自动包含 `miuix-core` 与 `miuix-squircle` |
| `miuix-preference` | 设置项与下拉/动作菜单 | 依赖 `miuix-ui` |
| `miuix-icons-symbol` | 可变 Symbol 图标 `MiuixIcons` | 可独立使用 |
| `miuix-glass` | 玻璃表面与组件 | Android 端 `minSdk 24`，低于 API 33 退化为不透明 |
| `miuix-blur` | 模糊效果 | Android 端需要 `minSdk 33` |
| `miuix-nav` | 自包含导航库 | 可独立使用 |
| `miuix-material` | 渲染原语与材质定义 | 一般由上游传递引入 |

> 版本号以 Maven Central 最新为准；`<version>` 处填写实际版本。

## 2. 应用主题

用 `ThemeController` 控制配色模式，用 `MiuixTheme` 包裹根内容：

```kotlin
@Composable
fun App() {
    // 模式：System / Light / Dark / MonetSystem / MonetLight / MonetDark
    val controller = remember { ThemeController(ColorSchemeMode.System) }
    MiuixTheme(controller = controller) {
        // 应用内容
    }
}
```

- **动态取色（Monet）**：`ColorSchemeMode.MonetSystem` 默认取系统壁纸颜色；传 `keyColor = Color(0xFF3482FF)` 可从种子色生成，并可配 `paletteStyle`、`colorSpec`。
- **读取主题值**：`MiuixTheme.colorScheme`（颜色）、`MiuixTheme.textStyles`（文字样式）、`MiuixTheme.colorSchemeMode`、`MiuixTheme.isDynamicColor`。
- **自定义文字样式**：`MiuixTheme(controller, textStyles = defaultTextStyles(title1 = TextStyle(...)))`。

> 主题入口（`MiuixTheme` / `ThemeController` / `ColorSchemeMode` / `defaultTextStyles`）位于 theme 包，具体 import 以 IDE 补全为准。

## 3. 页面骨架（最小可运行示例）

```kotlin
import top.yukonga.miuix.kmp.basic.Scaffold
import top.yukonga.miuix.kmp.basic.SmallTopAppBar

@Composable
fun HomeScreen() {
    Scaffold(
        topBar = { SmallTopAppBar(title = "标题") },
        content = { paddingValues ->
            Box(
                Modifier
                    .padding(top = paddingValues.calculateTopPadding())
                    .fillMaxSize()
            ) {
                // 页面内容
            }
        }
    )
}
```

带大标题、底部导航、滚动行为的完整骨架见 `references/patterns.md`。

## 4. 组件选型速查（需求 → Miuix 组件）

| 界面需求 | 优先组件 |
|---|---|
| 页面结构 | `Scaffold` |
| 顶部标题栏 | `SmallTopAppBar` / `TopAppBar`（大标题） |
| 底部导航切换 | `NavigationBar` + `NavigationBarItem` |
| 大屏侧边导航 | `NavigationRail` |
| 内容分组容器 | `Card` / `Surface` |
| 点击操作 | `Button`（主/次）、`TextButton`、`IconButton` |
| 文字输入 | `TextField` |
| 设置行（开关/复选/单选/滑块） | `SwitchPreference` / `CheckboxPreference` / `RadioButtonPreference` / `SliderPreference` |
| 可点击跳转行 | `ArrowPreference` |
| 下拉选择（单选） | `OverlayDropdownPreference`（Scaffold 内） / `WindowDropdownPreference` |
| 动作菜单 | `OverlayDropdownMenu` / `OverlayIconDropdownMenu`（Scaffold 内） |
| 确认/提示弹窗 | `OverlayDialog`（Scaffold 内） / `WindowDialog` |
| 底部抽屉 | `OverlayBottomSheet`（Scaffold 内） / `WindowBottomSheet` |
| 临时提示 | `Snackbar` + `SnackbarHost` |
| 搜索 | `SearchBar` / `GlassSearchOverlay` |
| 玻璃质感界面 | `Glass*` 组件（见 components.md） |
| 分隔线 | `Divider` / `HorizontalDivider` / `VerticalDivider` |
| 状态叠加 | `Badge`、`ProgressIndicator` |

> 完整目录（含每个组件所属模块、包、用途与文档链接）见 `references/components.md`。

## 参考资料

- `references/components.md` — 全量组件目录（按 `miuix-ui` / `miuix-preference` / `miuix-glass` 分组，含包名与官方文档 URL）。
- `references/patterns.md` — 标准页面范式与设计规范：完整 Scaffold 骨架、设置页、列表页、表单、对话框、搜索页、玻璃界面，以及 HyperOS 排版/颜色/间距约定。
