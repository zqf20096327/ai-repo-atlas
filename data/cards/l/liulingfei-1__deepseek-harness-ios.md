# liulingfei-1/deepseek-harness-ios

⭐ 18 · Swift · GPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/liulingfei-1/deepseek-harness-ios) · 个人维护 · 中文 README

**把 DeepSeek Harness Agent 工作流带到 iPhone 的原生客户端**

原生 SwiftUI iOS Agent 客户端：模型推理由用户自配的 BYOK API 完成，Agent loop、文件工作区、会话、轨迹、iOS 设备工具（OCR/位置/通知等）与 Linux 命令（内嵌 iSH ARM64 Alpine guest）默认在本机执行，不转发到服务器。支持 Cordis Host-half JavaScript 插件与原生 Sidecar、append-only 轨迹与脱敏日志。定位为个人 Xcode 侧载的实验性项目，非 App Store 发行版，非官方 DeepSeek Harness 客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- BYOK 模型层：DeepSeek、OpenAI-compatible、Anthropic 请求适配，Key 存本机 Keychain
- 内嵌 OpenMinis/iSH ARM64 Alpine guest 执行 shell 命令与插件 Node Host
- Cordis Host-half 插件：市场/GitHub/ZIP 安装，支持启停/替换/回滚
- append-only trajectory、run/turn/step 观测与诊断导出

## 适用场景

- 在 iPhone 上以自有 API Key 运行带工具调用的 Agent 会话
- 在手机本机沙箱内执行 Linux 命令与 JavaScript 插件
- 需要可追溯轨迹与脱敏诊断的个人 Agent 调试工作流

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L17: Harness Mobile 不是网页壳，也不会把命令悄悄转发到服务器。它是一个原生 SwiftUI Agent 客户端：模型推理由用户配置的 HTTPS API 完成；Agent loop、文件工作区、会话、轨迹、iOS 工具、
> L35: - **BYOK 模型层**：DeepSeek、OpenAI-compatible 与 Anthropic 请求适配；模型与 API Key 可按会话选择。
> L81: |Agent loop|多轮工具调用、取消/恢复、任务状态、计划、todo、上下文注入、会话与受限本地子 Agent|

## 星数曲线

```mermaid
xychart-beta
    title "liulingfei-1/deepseek-harness-ios 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-12-03", "2026-12-07", "2026-12-19", "2026-12-22"]
    y-axis "stars" 16 --> 20
    line [17, 18, 19, 18, 18]
```

2026-11-23 17 → 2026-12-22 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `75abdc3b57fc` · [字段定义](../../DATASET.md)*
