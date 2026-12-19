# stlin256/DSH-Harmony

⭐ 27 · TypeScript · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/stlin256/DSH-Harmony) · [官网](https://stlin256.github.io/DSH-Harmony/) · 个人维护 · 中文 README

**给鸿蒙用户提供 DeepSeek Harness 的原生移动客户端**

以 ArkUI/ArkTS 构建的 HarmonyOS 原生客户端，将 DeepSeek Harness 的工作空间、会话、工具调用与实时输出带到手机端：提供计划与子代理谱系展示、工作区文件只读预览、单次工具调用审批、插件管理、自动化任务、分级通知与桌面服务卡片。登录支持 Harness 原生连接与可选的 Passkey；通过 @dsh-harmony/plugin 插件连接 DSH 服务，需自建服务端。Releases 提供 ARM64 社区版 HAP，也可从源码构建；AppGallery 商店版本标注准备中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- ArkUI 原生界面：会话、工具调用、审批、文件预览一体化工作流
- 单次授权审批机制：只放行当前工具调用，不改变会话权限
- HarmonyOS 分级通知与桌面服务卡片，社区构建支持 Push Kit 即时推送
- 通过 @dsh-harmony/plugin 插件连接 DSH，支持版本核对

## 适用场景

- 在鸿蒙手机上查看和推进 DeepSeek Harness 的执行任务
- 移动端审批高风险工具调用并接收完成/失败通知
- 通过桌面卡片随时了解工作区与任务状态

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L23: DSH Harmony 将 DeepSeek Harness 的工作空间、会话、工具调用和实时输出带到 HarmonyOS，并以 ArkUI 构建为触控、键盘、安全区与系统返回重新设计的原生界面。
> L92: App 需要 `@dsh-harmony/plugin` 才能连接 DSH。把下面这一句发给 DSH，支持 `plugin_manager` 的 Agent 会完成插件安装并核对版本：

## 星数曲线

```mermaid
xychart-beta
    title "stlin256/DSH-Harmony 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-28", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 19 --> 28
    line [20, 22, 23, 25, 26, 27, 27]
```

2026-11-20 20 → 2026-12-19 27（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b4e98b166702` · [字段定义](../../DATASET.md)*
