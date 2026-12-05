# devinjones812/zero-harness

⭐ 11 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/devinjones812/zero-harness) · 个人维护

**极简终端编码 Agent：用任意 OpenAI/Anthropic 兼容模型改代码**

以 Python 编写（不到 4,000 行、9 个工具、约 700 词系统提示）的终端 agent，供开发者在命令行中驱动 LLM 完成编码任务。机制上提供会话内模型切换、轻量自动审批（auto-review）、长会话摘要与恢复、上下文未满前的总结、后台子代理（最多 4 个并行、各自 git worktree 中改码）、/undo 撤销编辑与 /self-improve 自修复（在新实例中定位并修复自身问题）。限制：仅支持 macOS，需 uv 与 OpenAI 或 Anthropic API key，auto-review 需 OpenAI 或 TYPESAFE_API_KEY。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- /self-improve 在自身源码中定位并修复问题后重载会话
- /model 列出各 provider 最新模型，会话中途切换不丢上下文
- 子代理在独立 git worktree 中编辑，一次审批合并，/undo 可回退
- 读取 ~/.zero/AGENTS.md 与项目 AGENTS.md/CLAUDE.md 作为规则，支持 SKILL.md 技能

## 适用场景

- 在终端里用自选模型执行文件读写、编辑、grep 等编码任务
- 让子代理并行做搜索/研究而不占用主会话上下文
- 遇到 agent 行为异常时用 /self-improve 让其修复自身代码

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A lightweight terminal agent harness designed for efficiency and reliability. Under 4,000 lines of Python, 9 tools, 
> L22: - **Any model.** `/model` lists each provider's newest models. Switch mid-session without losing context. Ask zero 

## 星数曲线

```mermaid
xychart-beta
    title "devinjones812/zero-harness 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-03 10 → 2026-12-05 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `bf82265f44f4` · [字段定义](../../DATASET.md)*
