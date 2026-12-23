# wan-huiyan/agent-review-panel

⭐ 39 · JavaScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/wan-huiyan/agent-review-panel) · 个人维护

**Claude Code 插件：多 agent 对抗式评审团审查代码与方案**

以 Claude Code 插件形式运行的结构化多视角评审工具：4–6 个 reviewer 先独立评审代码、计划或文档，再进行 1–3 轮对抗式辩论，最后由独立 judge 基于核实证据裁决分歧。包含 9 组自动检测信号、领域清单与反群体思维机制（盲评、谄媚检测、相关偏差警告），每轮成本约 $3–$20 Opus tokens、耗时 6–15 分钟，面向高风险评审而非日常代码审查。运行于 Claude Code CLI/IDE/Desktop Code 标签页及 Agent SDK，不支持 claude.ai 网页聊天与裸 Anthropic API。可选安装 VoltAgent 专家 agent 将通用 persona 升级为领域专家。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4–6 个独立 reviewer 并行评审后进行对抗式辩论，judge 裁决分歧
- 反群体思维机制：盲终评、谄媚检测、相关偏差警告
- 9 组自动检测信号与内置领域清单，按内容匹配专家 persona
- 输出 Markdown 报告、过程日志与交互式 HTML 仪表盘三个文件

## 适用场景

- 安全敏感代码或难以回退的架构决策需要多视角评审
- 自己太接近项目，需要压力测试方案或文档
- 高风险计划需要第二/第三/第四方意见

## 场景标签

`多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L5: **4–6 AI reviewers independently evaluate your code, plan, or docs, debate each other's findings, then a judge resol
> L11: > Runs only on Claude Code surfaces (CLI, IDE extension, Desktop "Code" tab) and the Claude Agent SDK. Does not wor

## 星数曲线

```mermaid
xychart-beta
    title "wan-huiyan/agent-review-panel 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-30", "2026-12-05", "2026-12-23"]
    y-axis "stars" 36 --> 40
    line [37, 38, 39, 39]
```

2026-11-24 37 → 2026-12-23 39（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `75762717cf60` · [字段定义](../../DATASET.md)*
