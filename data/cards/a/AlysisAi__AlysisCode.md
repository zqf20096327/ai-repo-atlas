# AlysisAi/AlysisCode

⭐ 248 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/AlysisAi/AlysisCode) · [官网](https://alysisai.com) · 组织维护

**桌面 AI 助手：编码、文档与自动任务代理**

Alysis 是面向桌面端的 AI 助手应用，由三组代理组成：Code owls 在用户项目中构建、修复、测试软件并支持回滚检查点；Work owls 将笔记、文件与研究转成文档、表格、幻灯片与 PDF；Owls 以记忆与例程形式在本地、云端或 Android 上持续执行任务。支持接入 Claude、GPT、Gemini、DeepSeek 或经 Ollama/LM Studio 的本地模型，可自带 API key。Shell 命令默认沙箱执行，敏感操作需审批。本仓库含 Apache-2.0 引擎与 CLI，桌面应用支持 macOS（Apple silicon）与 Windows（x64）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Code/Work/Owls 三类代理分别覆盖编码、文档生成与持续例程任务
- 支持接入 Claude、GPT、Gemini、DeepSeek 及 Ollama/LM Studio 本地模型，可自带 key
- Shell 命令默认沙箱执行，对外发布/支付/删除类操作默认等待用户批准
- 同一引擎提供 macOS/Linux/Windows 的 CLI，安装器自动管理 Python

## 适用场景

- 让 AI 代理在自己的代码仓库中构建、修复并测试软件
- 将笔记与研究材料转成文档、表格、幻灯片和 PDF
- 设置例程任务让代理在夜间持续运行并汇总完成清单
- 通过 Ollama 或 LM Studio 使用本地模型运行代理

## 场景标签

`编码 Agent` `AI 助手` `AI 写作` · 领域:编码与开发

## 证据(README 行号)

> L9:  Alysis is an AI assistant for your desktop: a team of AI agents (owls) that write, research, build software and kee
> L33: > **Any AI model, no lock-in.** Use Claude, GPT, Gemini, DeepSeek or a local model with Ollama or LM Studio. Bring 
> L83: |`src/alysis_code/`|The engine and the `alysis` CLI: agent loop, model providers, tools, MCP client, sandboxing|

## 星数曲线

```mermaid
xychart-beta
    title "AlysisAi/AlysisCode 星数(近 22 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 228 --> 249
    line [229, 230, 232, 231, 232, 233, 235, 236, 237, 238, 240, 241, 242, 243, 244, 245, 244, 245, 246, 245, 246, 248]
```

2026-11-22 229 → 2026-12-21 248（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `9abf3e0a0810` · [字段定义](../../DATASET.md)*
