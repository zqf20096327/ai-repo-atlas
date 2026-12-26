# regyssilveira/RadIA-Plugin

⭐ 41 · Pascal · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/regyssilveira/RadIA-Plugin) · [官网](https://regys.com.br) · 个人维护

**Delphi IDE 内的 AI 助手插件：对话、代码生成与经同意的 Agent 工具**

通过 Open Tools API 集成到 Delphi 的 AI 助手插件，提供可停靠聊天、流式响应、代码解释/审查/重构/测试生成、Ghost Text 补全，以及连接真实 IDE 工具的原生 Agent：检查与编辑项目、构建、运行 DUnitX 测试、控制调试器、操作 Form Designer，动作需计划审批与用户同意，路径限定于授权工作区。支持 Codex/Claude/Gemini/Copilot 等外部 CLI 作为执行器，并提供 MCP 工具桥。仅支持 Delphi 12/13（Win32/IDE64），Delphi 11 不在支持矩阵内。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生 Agent 可检查/编辑项目、构建、运行测试、控制调试器并收集验证证据
- 214 个内置工具的运行时目录与风险分级、变更需同意的安全模型
- 支持外部 CLI 执行器（Codex/Claude/Gemini/Copilot）与 MCP 工具桥
- 凭据用 Windows DPAPI 本地保护，代码不经用户操作不发送给 provider

## 适用场景

- 在 Delphi IDE 内通过对话完成建项、修复构建、跑测试与调试
- 对既有代码做语义重构并逐块审查接受变更
- 将完整开发目标委托给外部 CLI Agent 执行

## 场景标签

`AI 助手` `代码生成` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: RadIA connects chat, code generation, and an agent to real IDE tools. It can inspect and edit a
> L84: - a **provider** connects chat to a model through an API, local endpoint, or declared transport;
> L85: - the **native agent** runs tools, consent, and checkpoints inside RadIA;

## 星数曲线

```mermaid
xychart-beta
    title "regyssilveira/RadIA-Plugin 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 40 --> 42
    line [41, 41]
```

2026-11-27 41 → 2026-12-26 41（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f0b1eb1255a1` · [字段定义](../../DATASET.md)*
