# cjosn/babywhale

⭐ 20 · Dart · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/cjosn/babywhale) · [官网](https://github.com/cjosn/babywhale/releases/latest) · 个人维护 · 中文 README

**Android 上的 DeepSeek Harness 本机引擎客户端**

基于 Flutter 的 Android 应用，通过免 Root 的 PRoot 方式在手机本机运行 DeepSeek Harness（DSH 0.2.2-rc.5）引擎，提供会话、工作区、文件、终端、计划任务、子智能体、插件、MCP 与技能等工具链，数据保留在设备内；也可作为客户端连接电脑/服务器上的 DSH。内置 Blender 工作台、Sculta 3D 实时可视化与基于 CDP 的本机 Chromium 驱动。提供 arm64 APK 安装包，源码构建需 Flutter、JDK 17、Android SDK 36、Node.js 24。代码以 AGPL-3.0 发布，sdk/ 与 examples/ 为 MIT。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 免 Root 的 PRoot 本机引擎，内置 DSH 0.2.2-rc.5
- 支持本机 / SSH / 远程主机三种模式切换
- Blender 多页面工作台与 Sculta 3D 实时可视化（WASM + three.js）
- 插件市场、MCP、技能与系统级插件随包装配

## 适用场景

- 在手机上本地运行 AI 智能体并保留数据在设备内
- 用手机遥控电脑或服务器上的 DSH
- 在移动端进行 Blender 建模与 3D 预览

## 场景标签

`AI 助手` `Agent 框架` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L3: **把 DeepSeek Harness 装进手机。**
> L18: 手机上的 AI 客户端大多只是个壳：模型在云端，工具在云端，你的文件、终端、项目全都不在。大肥鱼走的是另一条路——**把一个完整的 DeepSeek Harness 引擎塞进 Android**。
> L52: 本机 PRoot 引擎，免 Root、免 Termux；内置 DSH 0.2.2-rc.5，支持本机 / SSH / 远程主机三种模式切换

## 星数曲线

```mermaid
xychart-beta
    title "cjosn/babywhale 星数(近 8 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 6 --> 21
    line [7, 8, 9, 10, 11, 12, 18, 20]
```

2026-12-16 7 → 2026-12-25 20（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `4bf5f738d6ba` · [字段定义](../../DATASET.md)*
