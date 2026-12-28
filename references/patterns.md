# 页面范式与设计规范

本文档提供可直接套用的 Miuix 页面写法，以及 HyperOS 排版/颜色/间距约定。示例代码已按官方 API 校准，具体 import 语句以 IDE 补全为准（包根见 `components.md` 顶部）。

## 0. 常用 import 速记

```kotlin
// 布局与控件
import top.yukonga.miuix.kmp.basic.Scaffold
import top.yukonga.miuix.kmp.basic.TopAppBar
import top.yukonga.miuix.kmp.basic.SmallTopAppBar
import top.yukonga.miuix.kmp.basic.MiuixScrollBehavior
import top.yukonga.miuix.kmp.basic.rememberTopAppBarState
import top.yukonga.miuix.kmp.basic.Button
import top.yukonga.miuix.kmp.basic.TextButton
import top.yukonga.miuix.kmp.basic.IconButton
import top.yukonga.miuix.kmp.basic.TextField
import top.yukonga.miuix.kmp.basic.Card
import top.yukonga.miuix.kmp.basic.HorizontalDivider
import top.yukonga.miuix.kmp.basic.Icon
// 设置项
import top.yukonga.miuix.kmp.preference.SwitchPreference
import top.yukonga.miuix.kmp.preference.ArrowPreference
import top.yukonga.miuix.kmp.preference.OverlayDropdownPreference
// 浮层
import top.yukonga.miuix.kmp.overlay.OverlayDialog
// 主题与图标
import top.yukonga.miuix.kmp.theme.MiuixTheme
import top.yukonga.miuix.kmp.icons.MiuixIcons
```

## 1. 完整页面骨架（大标题顶栏 + 底部导航 + 滚动列表）

```kotlin
@Composable
fun MainScreen() {
    val topAppBarScrollBehavior = MiuixScrollBehavior(rememberTopAppBarState())

    Scaffold(
        topBar = {
            TopAppBar(
                title = "首页",
                largeTitle = "首页", // 不指定则用 title
                navigationIcon = {
                    IconButton(onClick = { /* 导航 */ }) {
                        Icon(MiuixIcons.Back, contentDescription = "返回")
                    }
                },
                scrollBehavior = topAppBarScrollBehavior
            )
        },
        bottomBar = {
            val pages = listOf("首页", "设置")
            val icons = listOf(MiuixIcons.VerticalSplit, MiuixIcons.Settings)
            var selectedIndex by remember { mutableStateOf(0) }
            NavigationBar {
                pages.forEachIndexed { index, label ->
                    NavigationBarItem(
                        selected = selectedIndex == index,
                        onClick = { selectedIndex = index },
                        icon = icons[index],
                        label = label,
                    )
                }
            }
        },
        content = { paddingValues ->
            LazyColumn(
                contentPadding = paddingValues,
                modifier = Modifier
                    .fillMaxSize()
                    .nestedScroll(topAppBarScrollBehavior.nestedScrollConnection)
            ) {
                items(20) { index ->
                    ArrowPreference(title = "Item $index", onClick = { /* 点击 */ })
                    if (index < 19) HorizontalDivider()
                }
            }
        }
    )
}
```

要点：内容区用 `paddingValues`（含 `calculateTopPadding()`）处理顶栏/底栏遮挡；列表绑定 `nestedScroll` 让大标题随滚动折叠。

## 2. 设置页

```kotlin
@Composable
fun SettingsScreen() {
    var notif by remember { mutableStateOf(false) }
    var wifiOnly by remember { mutableStateOf(true) }

    Scaffold(topBar = { SmallTopAppBar(title = "设置") }) { paddingValues ->
        LazyColumn(contentPadding = paddingValues, modifier = Modifier.fillMaxSize()) {
            item {
                SwitchPreference(title = "接收通知", checked = notif, onCheckedChange = { notif = it })
            }
            item {
                SwitchPreference(
                    title = "仅 Wi-Fi 下载",
                    summary = "开启后仅在 Wi-Fi 下自动下载",
                    checked = wifiOnly,
                    onCheckedChange = { wifiOnly = it }
                )
            }
            item { HorizontalDivider() }
            item { ArrowPreference(title = "关于", onClick = { /* 跳转 */ }) }
        }
    }
}
```

## 3. 分组列表

用 `SmallTitle` 或 `Text` 作分组标题，`HorizontalDivider` 分隔，`ArrowPreference` 作可点击行。

```kotlin
LazyColumn(contentPadding = paddingValues, modifier = Modifier.fillMaxSize()) {
    item { SmallTitle(text = "通用") }
    item { ArrowPreference(title = "显示", onClick = { /* ... */ }) }
    item { ArrowPreference(title = "声音", onClick = { /* ... */ }) }
    item { HorizontalDivider() }
    item { SmallTitle(text = "账户") }
    item { ArrowPreference(title = "登录", onClick = { /* ... */ }) }
}
```

## 4. 表单页

```kotlin
@Composable
fun LoginForm() {
    var name by remember { mutableStateOf("") }
    var password by remember { mutableStateOf("") }
    var showPwd by remember { mutableStateOf(false) }

    Scaffold(topBar = { SmallTopAppBar(title = "登录") }) { paddingValues ->
        Column(
            modifier = Modifier
                .padding(paddingValues)
                .padding(horizontal = 26.dp)
                .fillMaxSize(),
            verticalArrangement = Arrangement.spacedBy(12.dp)
        ) {
            TextField(value = name, onValueChange = { name = it }, label = "用户名")
            TextField(
                value = password,
                onValueChange = { password = it },
                label = "密码",
                visualTransformation = if (showPwd) VisualTransformation.None else PasswordVisualTransformation(),
                keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Password),
                trailingIcon = {
                    IconButton(onClick = { showPwd = !showPwd }) {
                        Icon(MiuixIcons.Rename, contentDescription = "切换密码可见")
                    }
                }
            )
            Spacer(Modifier.height(8.dp))
            Button(
                onClick = { /* 提交 */ },
                colors = ButtonDefaults.buttonColorsPrimary(),
                modifier = Modifier.fillMaxWidth()
            ) { Text("登录") }
        }
    }
}
```

## 5. 对话框（必须放在 Scaffold 内）

```kotlin
@Composable
fun DialogExample() {
    var show by remember { mutableStateOf(false) }
    var option by remember { mutableStateOf(false) }

    Scaffold {
        Column(verticalArrangement = Arrangement.spacedBy(8.dp)) {
            TextButton(text = "显示对话框", onClick = { show = true })
        }
        OverlayDialog(
            title = "高级设置",
            show = show,
            onDismissRequest = { show = false }
        ) {
            Card {
                SwitchPreference(
                    title = "实验性功能",
                    summary = "启用尚在开发中的功能",
                    checked = option,
                    onCheckedChange = { option = it }
                )
            }
            Row(
                horizontalArrangement = Arrangement.SpaceBetween,
                modifier = Modifier.padding(top = 12.dp)
            ) {
                TextButton(text = "取消", onClick = { show = false }, modifier = Modifier.weight(1f))
                Spacer(Modifier.width(16.dp))
                TextButton(
                    text = "确认",
                    onClick = { show = false },
                    modifier = Modifier.weight(1f),
                    colors = ButtonDefaults.textButtonColorsPrimary() // 主题强调色
                )
            }
        }
    }
}
```

## 6. 下拉选择（单选）

```kotlin
var selected by remember { mutableStateOf(0) }
val options = listOf("选项 1", "选项 2", "选项 3")

// Overlay 变体需在 Scaffold 内
OverlayDropdownPreference(
    title = "下拉选择",
    items = options,
    selectedIndex = selected,
    onSelectedIndexChange = { selected = it }
)
```

## 7. 搜索页

```kotlin
var query by remember { mutableStateOf("") }

Scaffold(topBar = { SmallTopAppBar(title = "搜索") }) { paddingValues ->
    Column(Modifier.padding(paddingValues).padding(horizontal = 26.dp)) {
        TextField(
            value = query,
            onValueChange = { query = it },
            label = "搜索",
            useLabelAsPlaceholder = true,
            leadingIcon = { Icon(MiuixIcons.Search, contentDescription = "搜索") }
        )
        // 结果列表 ...
    }
}
```

> 若需全屏液态玻璃搜索体验，使用 `GlassSearchOverlay`（见 `components.md` 玻璃组件）。

## 8. 临时提示（Snackbar）

```kotlin
val snackbarHostState = remember { SnackbarHostState() }
val scope = rememberCoroutineScope()

Scaffold(
    snackbarHost = { SnackbarHost(state = snackbarHostState) },
    topBar = { SmallTopAppBar(title = "标题") },
    floatingActionButton = {
        FloatingActionButton(onClick = {
            scope.launch { snackbarHostState.showSnackbar("这是一条消息！") }
        }) { Icon(MiuixIcons.Info, contentDescription = "提示") }
    },
    content = { paddingValues -> /* ... */ }
)
```

## 9. 玻璃界面

玻璃组件（`miuix-glass`）用于半透明质感界面：`GlassTopAppBar`、`GlassNavigationBar`、`GlassDialog`、`GlassBottomSheet`、`GlassFloatingActionButton` 等。要点：

- 按钮、顶栏、底栏、标签栏可直接用于页面布局。
- `GlassDialog` / `GlassBottomSheet` / `GlassDropdownPreference` 需要 `Scaffold`。
- 弹窗菜单需要整页 `BoxScope`；背景采样不能包含玻璃表面自身。

```kotlin
// 玻璃对话框（仍需 Scaffold 宿主）
GlassDialog(title = "确认", show = show, onDismissRequest = { show = false }) {
    GlassDialogButton(text = "确定", onClick = { show = false })
}
```

## 10. 设计规范（HyperOS 质感要点）

### 颜色
- 一律通过 `MiuixTheme.colorScheme.*` 取色，**禁止硬编码 `Color(0xFF...)`**。
- 常用角色：`surface`（背景）、`onSurface`（主文字）、`onSurfaceVariantSummary`（次级/摘要文字）、`primary` / `onPrimary`（强调）、`secondaryContainer` / `onSecondaryContainer`（次级容器）、`windowDimming`（遮罩）。
- 强调色优先用主题 `primary`；切换开关、主按钮用 `ButtonDefaults.buttonColorsPrimary()` / `textButtonColorsPrimary()`。

### 文字
- 用 `MiuixTheme.textStyles.*`（如 `main`、`title1`、`body2`、`button`）控制字号与字重，不要自造字号。
- 标题 / 正文 / 摘要分级：`Text`、`SmallTitle`、`Text`（`body2` 作摘要）。

### 间距与圆角
- 页面水平内容边距默认 `26.dp`（与 `TopAppBar` 标题边距一致）。
- 圆角、内边距优先使用组件默认（`ButtonDefaults.CornerRadius`、`TextFieldDefaults.CornerRadius` 等），保持一致性。

### 层级与状态
- 用 `Card` / `Surface` 分组，`HorizontalDivider` 分隔，`Badge` 叠加状态，`ProgressIndicator` 表达加载。
- 交互元素必须有状态反馈：`enabled`、`checked`、`selected`、`holdDownState`（按压态）。

### 主题能力
- 使用 `ColorSchemeMode.System` 自动跟随系统深色模式；需要更贴合壁纸时用 `MonetSystem` 动态取色。
- 深色与浅色都要自检对比度，避免固定浅色文字或背景。
