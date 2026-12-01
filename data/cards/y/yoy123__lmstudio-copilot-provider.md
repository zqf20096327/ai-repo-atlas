# yoy123/lmstudio-copilot-provider

⭐ 45 · TypeScript · MIT · 推送 2026-11-16 · [GitHub](https://github.com/yoy123/lmstudio-copilot-provider) · [官网](https://github.com/yoy123/lmstudio-copilot-provider#readme) · 个人维护

**让 VS Code Copilot Chat 使用本地 LM Studio 模型的扩展**

VS Code 扩展，将 LM Studio 模型加入 Copilot Chat 模型选择器，支持流式响应、工具调用与终端/文件工具。本地安装 LM Studio 后开箱即用，可自动启动服务并按需加载模型；亦支持远程服务器、SSH 隧道与 OpenAI 兼容后端。提供实验性内联补全与可选的 A1111/DALL-E 图像生成。要求 VS Code 1.104.0+，MIT 许可，通过 Marketplace/Open VSX 分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将 LM Studio 模型接入 Copilot Chat 模型选择器并流式输出
- 本地自动启动 LM Studio 与懒加载模型，远程服务器免本地 CLI
- 支持工具调用，含 MCP 工具 schema 内联与按上下文预算选择
- 可选 A1111/DALL-E 兼容图像生成与实验性内联补全

## 适用场景

- 在 Copilot Chat 中使用本地模型对话与编码
- 连接局域网或容器中运行的 LM Studio 服务器
- 为本地模型启用工具调用与图像生成

## 场景标签

`AI 助手` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L3: Run local LM Studio models inside VS Code Copilot Chat with streaming responses, tool calling, and optional image ge
> L14: - Adds LM Studio models to the Copilot Chat model picker
> L17: - Supports remote LM Studio servers without local CLI dependencies

## 星数曲线

```mermaid
xychart-beta
    title "yoy123/lmstudio-copilot-provider 星数(近 6 点)"
    x-axis ["2026-10-29", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-21", "2026-12-01"]
    y-axis "stars" 38 --> 46
    line [40, 39, 43, 44, 45, 45]
```

2026-10-29 40 → 2026-12-01 45（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `a4535b1b7bb0` · [字段定义](../../DATASET.md)*
