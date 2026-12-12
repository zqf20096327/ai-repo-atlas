# WSK-build/DSHBox

⭐ 862 · Kotlin · GPL-3.0 · 推送 2026-12-08 · [GitHub](https://github.com/WSK-build/DSHBox) · [官网](https://wsk-build.github.io/DSHBox/) · 个人维护 · 中文 README

**Android 上的 DeepSeek Harness 移动端工作台：本地或远程运行 DSH**

开源 Android 应用，为 DeepSeek Harness（DSH）提供移动端载体：可在手机/平板本地通过 PRoot + Debian 沙箱装配 Node.js 运行层运行 DSH，也可扫码/粘贴配对链接远程连接其他设备上的 DSH。配套终端、文件管理器、内嵌浏览器自动化（24 项工具）、手机操控（40 项能力）、插件市场与双渲染（系统 WebView / 内置 GeckoView）等组件。无需 Root 与 Termux；ADB/Root 属可选开发者模式。DSH 层与 App 分离，可独立升级。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 PRoot + Debian 沙箱运行 DSH，或扫码/粘贴远程连接
- 内嵌浏览器开放 24 项网页操作工具，手机操控提供 40 项能力与审批拦截
- 系统 WebView 与内置 GeckoView 158 双渲染变体，同签名可覆盖安装
- 插件市场内置两大实时数据源，随包 pnpm 与镜像源探测

## 适用场景

- 在手机上随身运行和管理 DSH Agent 会话
- 连接电脑或其他设备上的 DSH 远程使用
- 让 AI 通过浏览器自动化和手机操控执行任务
- 在移动端浏览、安装和管理 DSH 插件

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L16: **DSHBox** is an open-source mobile app for **DeepSeek Harness (DSH)**. It can run DSH locally on your phone or tab
> L27: |本地运行|在移动端装配 PRoot + Debian 沙箱，按引导依次获取 Debian / Node.js 运行层与独立 DSH 层，本地运行 DSH|

## 星数曲线

```mermaid
xychart-beta
    title "WSK-build/DSHBox 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 622 --> 876
    line [643, 657, 672, 690, 709, 730, 736, 745, 755, 765, 771, 778, 787, 788, 791, 799, 807, 817, 820, 824, 832, 838, 840, 849, 855]
```

2026-11-13 643 → 2026-12-12 855（+212）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `a658e02ac956` · [字段定义](../../DATASET.md)*
