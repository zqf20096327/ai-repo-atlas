# Vidwaansinghania/AI-Skills

⭐ 10 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/Vidwaansinghania/AI-Skills) · 个人维护

**金融与写作领域 AI agent 技能集（7 个 SKILL.md 提示词）**

七个以 Agent Skills 开放格式编写的 Markdown 技能文件，部分附 Python 脚本：human-voice 约束生成文风、self-improve-suggestions 复盘 coding agent 会话、reconciliation-assistant 核对预算注释中的数字，以及拆分为多角色的投资委员会（宏观、买方分析、风控、组合管理）。支持复制进 Claude Code、Codex、Gemini CLI、Copilot、Cursor 等读取 skills 文件夹的 agent，也可直接粘贴给无技能机制的聊天助手。仓库采用 Apache-2.0（human-voice 为 MIT）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 个 SKILL.md 格式技能，兼容可读取 skills 文件夹的 agent
- 投资委员会拆分为宏观、买方分析、风控、组合管理四个角色依次接力
- 两个技能带带测试的 Python 脚本（会话复盘、数字核对）
- 无技能机制的聊天助手可粘贴 SKILL.md 到自定义指令使用

## 适用场景

- 让 coding agent 复盘自己的会话并沉淀技能
- 为公司构建并质询投资论点
- 为预算 vs 实际差异生成可核对数字的月末注释
- 约束 LLM 输出避免明显机器文风

## 场景标签

`提示工程` `编码 Agent` `金融量化` · 领域:Agent 开发

## 证据(README 行号)

> L3: Seven AI skills for finance, writing and getting better results from a coding agent. Each one is a plain Markdown pr
> L11: |human-voice|Rules that keep generated prose from reading like a language model wrote it: banned vocabulary, plain 


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `2e85cea3ad30` · [字段定义](../../DATASET.md)*
