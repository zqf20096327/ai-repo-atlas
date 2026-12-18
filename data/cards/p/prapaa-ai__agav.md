# prapaa-ai/agav

⭐ 210 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/prapaa-ai/agav) · [官网](https://agav.dev) · 组织维护

**终端内运行的多模型 AI 编码助手，可读写代码、跑测试**

以自包含二进制分发的终端编码 Agent：可在真实仓库中检查代码、编辑文件、运行测试并验证变更，支持交互式与会话式（CI 脚本）两种运行方式。机制上通过缓存上下文复用、限制重复工作、约束重试与预算来控制模型调用成本；会话可恢复/分支/导出，破坏性操作需人工批准，工具按动作授权，macOS/Linux 可沙盒执行命令。Apache 2.0 许可，不依赖 Node.js。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 一条命令安装的自包含二进制，无需 Node.js
- 支持 Anthropic/OpenAI/OpenRouter/NVIDIA NIM/Gemini/Ollama 等多 provider，可 /model 中途切换
- 非交互模式供脚本与 CI 使用，print 模式支持 JSON Schema 输出
- 通过缓存复用与重试/预算控制降低调用成本

## 适用场景

- 在终端里让 AI 检查仓库结构、解释代码或排查报错
- 让 Agent 修改代码并运行测试验证变更
- 在 CI 流水线中以非交互模式运行编码任务
- 通过 Ollama/llama.cpp/LM Studio 在本地模型上运行 Agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **Terminal-native autonomous agent for real repositories and projects**
> L47: agav --provider openai --model gpt-4o
> L92: In a Terminal-Bench 2.1 cost study using GPT-5.6 Luna at the same rates, Agav had a 15.2¢ median estimated trial co

## 星数曲线

```mermaid
xychart-beta
    title "prapaa-ai/agav 星数(近 10 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-30", "2026-12-06", "2026-12-09", "2026-12-18"]
    y-axis "stars" 186 --> 212
    line [188, 194, 198, 201, 203, 204, 205, 207, 208, 210]
```

2026-11-19 188 → 2026-12-18 210（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `e0dd5c9f2ac6` · [字段定义](../../DATASET.md)*
