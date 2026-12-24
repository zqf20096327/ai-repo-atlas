# varpsilon/hazzel

⭐ 32 · Python · Apache-2.0 · 推送 2026-11-23 · [GitHub](https://github.com/varpsilon/hazzel) · [官网](https://agenthazzel.vercel.app) · 个人维护

**面向开发者的终端编码 Agent，生成并审阅代码改动**

Hazzel 是一个运行在终端中的编码 agent，用户给出提示后读取文件、编辑代码、运行命令，每次写盘前以 diff 形式展示并等待确认，提供基于快照的选择性 /undo、项目根目录沙箱与 git 命令集成。以 Python 编写（自述约 1 万行），经 PyPI 分发，可用 uvx/pipx/pip 安装。接入 8 家模型提供商（BYOK 自带密钥），支持 Ollama 本地运行与 MCP stdio 客户端扩展，自述处于 early-stage（v1.6.2）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每次写盘前展示 diff 审批，自动快照支持选择性 /undo 与 /redo
- 支持 8 家提供商 BYOK，含 Ollama 本地免密钥零配置
- 内置仅用标准库实现的 MCP stdio 客户端与 SKILL.md 技能加载
- 提供 -p 单轮管道模式与 JSON 输出、退出码，可集成 CI

## 适用场景

- 在终端里让 AI 修复失败测试并逐步审批改动
- 用本地 Ollama 模型进行免密钥的代码编辑
- 在 CI 中以 JSON 输出和退出码跑单轮 agent 任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  A terminal coding agent you can actually read.
> L23: Every agent claims transparency. Hazzel is ~10k lines of Python you can trace end to end — `agent/core.py` is the w
> L58: * **Every write is a diff you approve, first.** Shell commands too — except a small allowlist of true read-onlys (`

## 星数曲线

```mermaid
xychart-beta
    title "varpsilon/hazzel 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-07", "2026-12-17", "2026-12-24"]
    y-axis "stars" 30 --> 33
    line [31, 32, 31, 32, 32]
```

2026-11-25 31 → 2026-12-24 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `9e21a9b6f777` · [字段定义](../../DATASET.md)*
