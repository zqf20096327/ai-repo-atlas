# skyegunasekaran/mikoshi

⭐ 5 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/skyegunasekaran/mikoshi) · 个人维护

**面向研究者的 LLM agent 集群实验运行时**

Mikoshi 是开源 Python 运行时，用于研究多个 LLM agent 在共享仓库中协作完成同一目标的行为：配置目标、agent 数量、模型与 token/时间/支出限制后，agent 通过共享 Markdown 页面与评论组织工作、编辑仓库文件并在 Docker 容器中执行命令；支持重复试验对比与自定义评分器，记录对话、动作、文件变更与成本供检视。输出 run.json 与 records.jsonl。需 Python 3.12+、Git、Docker 与 provider API key；单次试验会就地修改目标文件，运行完成不等于任务成功。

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

- 可变团队规模、模型、指令与资源限制的群集实验配置
- agent 通过共享 Markdown 页面与评论协调并编辑仓库文件
- 内置 OpenAI、Anthropic、Google Gemini 三类 provider，可经扩展添加
- 重复试验对比评估，评估数据与评分器置于目标之外

## 适用场景

- 研究多 agent 协作的涌现行为
- 按自有评分标准对比多次试验结果
- 检视 agent 会话、动作与成本记录

## 场景标签

`多智能体` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L5: Mikoshi is an open-source Python runtime for multi-agent AI research. Study how
> L19:  addressed comments, edit repository files, and run commands in Docker.
> L30: Requires **Python 3.12+, Git, Docker, and a provider API key**.

## 星数曲线

```mermaid
xychart-beta
    title "skyegunasekaran/mikoshi 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-02"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-11-29 5 → 2026-12-02 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `f503a8d2ba77` · [字段定义](../../DATASET.md)*
