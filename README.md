# Miuix Android UI Skill

让 AI Agent 在构建安卓 / Compose Multiplatform 界面时，规范使用 [Miuix](https://compose-miuix-ui.github.io/miuix/)（小米 HyperOS 设计风格的组件库），产出规范、美观的小米质感界面。

## 这是什么

`miuix-android-ui` 是一个面向 AI Agent 的 **Skill（技能包）**。当 Agent 需要开发安卓程序、Jetpack Compose / Compose Multiplatform 应用，或用户要求「小米 / HyperOS 风格」界面时，它会引导 Agent：

- 正确引入 Miuix 各模块依赖（`miuix-ui` / `miuix-preference` / `miuix-icons-symbol` / `miuix-glass` 等）与 `minSdk` 要求
- 使用 `MiuixTheme` + `ThemeController` 建立主题，支持深色模式与 Monet 动态取色
- 用 `Scaffold` 组织页面，正确处理 `Overlay*` / `Window*` 弹层宿主
- 按「界面需求 → 组件」选型，避免混用 Material3 组件、硬编码颜色
- 套用标准页面范式与 HyperOS 设计规范（颜色 / 文字 / 间距 / 层级）

## 目录结构

```
miuix-android-ui/
├── SKILL.md                  # 触发说明 + 硬性规则 + 依赖/主题/骨架/选型速查
└── references/
    ├── components.md         # 全量组件目录（模块/包/用途/官方文档链接）
    └── patterns.md           # 可套用的页面范式 + HyperOS 设计规范
```

## 安装（以豆包桌面端为例）

1. 将本仓库整个文件夹（含 `SKILL.md` 与 `references/`）放到本地技能目录，例如：

   ```
   C:\Users\<用户名>\Doubao\skills\miuix-android-ui\
   ```

2. 重启会话（或重新加载技能），Agent 即可发现并在匹配场景自动触发。

## 触发场景

- 用户要求开发安卓 / Compose / Compose Multiplatform 界面
- 用户明确要求「小米 / HyperOS 风格」界面
- 需要查询或使用 Miuix 组件（Scaffold、TopAppBar、NavigationBar、Button、TextField、Switch、Card、Preference、Dialog、Glass 等）

## 关于 Miuix

[Miuix](https://compose-miuix-ui.github.io/miuix/) 是严格还原 Xiaomi HyperOS 视觉与交互的 Compose Multiplatform 组件库，支持 Android、iOS、Desktop 等多平台。本技能内容基于其官方文档整理：

- [快速开始](https://compose-miuix-ui.github.io/miuix/zh_CN/guide/getting-started)
- [组件库](https://compose-miuix-ui.github.io/miuix/zh_CN/components/index)
- [主题系统](https://compose-miuix-ui.github.io/miuix/zh_CN/guide/theme)
- [GitHub](https://github.com/compose-miuix-ui/miuix)

> 说明：Miuix 处于实验阶段，API 可能随版本变化。组件具体参数与 import 以官方文档 / Dokka 为准。
