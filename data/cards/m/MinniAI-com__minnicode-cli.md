# MinniAI-com/minnicode-cli

⭐ 5 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/MinniAI-com/minnicode-cli) · [官网](https://minniai.com/minnicode) · 组织维护

**终端里的开源低成本编码 agent，可用自己的模型密钥**

MinniCode 是一个运行在终端的 MIT 开源编码 agent（beta 阶段）：用户用自然语言下达任务，它读取代码、修改文件、运行测试并使用 git。模型可自选：NVIDIA、OpenRouter、自有 Anthropic key 或本地模型（Ollama/LM Studio/任意 OpenAI 兼容端点），密钥保存在系统凭据库、不上传到 minniai.com。内置分层记忆、/plan 计划模式、auto 模式（pull request/merge 前停止）与 /undo 回退。提供 macOS/Linux/Windows 一键安装脚本，可离线使用本地模型运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多模型接入：NVIDIA、OpenRouter、Anthropic key 或本地 Ollama/LM Studio 端点
- auto 模式自动编辑与执行，在 pull request、merge 等风险步骤前停止，支持 /undo 回退
- 密钥存于本地系统凭据库，README 列明数据发送范围
- 内置分层记忆层与 /plan 计划、MCP 服务器、自定义 skills 支持

## 适用场景

- 用自己的 API key 或免费额度在终端完成代码修改与测试
- 完全离线用本地模型跑编码 agent
- 需要可控自动化的仓库维护（危险操作前确认）

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  The open source, low-cost, open-model coding agent for your terminal.
> L47: MinniCode is our own low-cost, open-model coding agent, open source under the MIT License. It
> L51: - **You pick the model.** NVIDIA, OpenRouter, Claude on your own Anthropic key, or a model on your

## 星数曲线

```mermaid
xychart-beta
    title "MinniAI-com/minnicode-cli 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-30"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-28 5 → 2026-12-30 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `e081acff0abd` · [字段定义](../../DATASET.md)*
