# obormot-mr/ctxgen

⭐ 3 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/obormot-mr/ctxgen) · 个人维护

**为 AI 编码助手打包代码上下文并生成项目规则的 Python CLI**

ctxgen 是一个 Python 命令行工具，含两个子命令：`pack` 在离线状态下把项目结构、API 映射、Git diff 和与任务相关的源文件按 token 预算打包成 Markdown 提示词，支持 AST 压缩、注释剥离、密钥遮蔽与严格预算校验（CI 退出码 2）；`init` 分析仓库（目录树、清单、AST/正则 API 图、神经网络架构）并为 AGENTS.md、.cursorrules、CLAUDE.md、GEMINI.md 等多种助手规则格式生成定制规则，此子命令需 OpenAI 兼容 API key。要求 Python 3.10+，从源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- pack 模式完全离线运行，无需 API key
- 基于 AST 的 Python 智能压缩与本地导入图自动拉取
- token 预算控制与 CI 严格模式（超限退出码 2）
- 支持生成 Cursor/Claude/Gemini/Copilot/Windsurf/Cline/Zed 等 9 种规则格式

## 适用场景

- 把仓库关键上下文按 token 预算喂给网页版 ChatGPT 类助手
- 为团队仓库一次性生成各 AI 编码工具的项目规则文件
- 在 CI 中校验上下文包不超出 token 限制
- 打包 Git diff 及相关文件辅助代码评审场景

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L8: **ctxgen** is a lightweight Python CLI utility that prepares high-signal repository context for AI coding assistants
> L11: 1. **`ctxgen init`** — analyzes a repository (directory tree, manifests, AST/regex Internal API map, and neural net
> L50: > `ctxgen pack` runs completely offline and does not require an API key.

## 星数曲线

```mermaid
xychart-beta
    title "obormot-mr/ctxgen 星数(近 2 点)"
    x-axis ["2026-12-26", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `dd6ced460870` · [字段定义](../../DATASET.md)*
