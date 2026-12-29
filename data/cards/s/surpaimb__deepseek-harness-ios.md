# surpaimb/deepseek-harness-ios

⭐ 8 · Swift · MIT · 推送 2026-12-23 · [GitHub](https://github.com/surpaimb/deepseek-harness-ios) · [官网](https://www.npmjs.com/package/dsh-ios-runtime) · 个人维护 · 中文 README

**在 iPhone/iPad 应用中嵌入 DeepSeek Harness 的 Swift SDK**

独立 SDK，将 DeepSeek Harness 与 NodeMobile 嵌入 iOS/iPadOS 应用进程内，通过 Swift 接口提供 ACP 会话流式输出、工具调用前的用户审批（session/request_permission）、重启后会话恢复（DSHLocalRuntime.openACP）以及按需加载 MCP 工具。应用自身负责 UI、账号、审批与模型配置，推理在所配置的服务上运行。通过 npm 安装后在 Xcode 中以本地 Swift Package 链接，捆绑 arm64 版 NodeMobile，要求 Xcode、Node.js 18+ 和 iOS/iPadOS 15+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ACP 会话流式输出与重启后按会话指纹恢复
- 工具执行前的用户审批机制（session/request_permission）
- 0.3 版本支持按需发现 MCP 工具与可选 DSHQuickJSPTC 产品
- 无 API key 时可用 SwiftUI 示例配合 mock 模型服务测试

## 适用场景

- 在 iOS 应用中集成 DeepSeek agent 会话与流式回复
- 工具读取文件等敏感操作前向用户弹出审批界面
- 应用重启后继续之前的 agent 对话
- 在模拟器中验证 ACP 会话恢复而无需真实 API key

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Run DeepSeek Harness inside an iPhone or iPad app.** Use Swift to stream replies, ask permission before a tool rea
> L7: This independent SDK embeds DeepSeek Harness and NodeMobile in your app process. Your app supplies its UI, accounts,
> L16: Both versions support ACP streaming, tool approvals and session recovery through `DSHLocalRuntime.openACP(scope:)`.

## 星数曲线

```mermaid
xychart-beta
    title "surpaimb/deepseek-harness-ios 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-29"]
    y-axis "stars" 3 --> 9
    line [4, 6, 7, 8, 8]
```

2026-12-21 4 → 2026-12-29 8（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `a419687e4c0f` · [字段定义](../../DATASET.md)*
