# lazy-robotics/RSS-Stage1-Audit

⭐ 4 · Python · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/lazy-robotics/RSS-Stage1-Audit) · 个人维护 · 中文 README

**为 RSS 2027 投稿者提供假设审计与同行锚定评审诊断的 Agent Skill**

以 Agent Skill 形式分发的机器人学 Stage 1 摘要自审工具：将盲化稿件交由 3 组 Advocate/Skeptic 评审面板做第一性原理批评，与 K=10 同轨 RSS 论文做 Plackett-Luce 排名与双向锚定对决，再经 3 次 Area Chair 多采样裁定输出 [1-4] 四档结论及 49 天 Extension Charter 规划。支持多模态 PDF 视觉审查、中英双语向量 PDF 报告、零 LLM 本地检查（replay/inspect）。明确声明与 RSS 无隶属关系，省略未校准的 P(Accept) 预测；盲化仅为启发式，要求本地核验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3× Advocate/Skeptic 面板 + 同轨盲评 Plackett-Luce 排名 + 3× Area Chair 裁定
- 多模态 PDF 视觉审查（--vision / --vision-cohort，脱敏拼版图）
- 输出 Pydantic v2 JSON 回执、Markdown 与中英双语向量 PDF 报告
- 提供零网络 replay 与零 LLM 本地 inspect 检查模式

## 适用场景

- RSS 投稿前自评 Stage 1 假设的四档就绪度
- 与同轨往届论文盲评对比了解相对位置
- 规划 Stage 2 前的 49 天扩展执行清单

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L24: **RSS-Stage1-Audit solves both failure modes by pairing first-principles single-paper critique with blind, same-tra
> L73: Install RSS-Stage1-Audit as a native **Agent Skill** across Codex, Claude Code, Gemini/Antigravity, and Cursor in o
> L99: *Supports 5 native backends: `codex:model[:effort]`, `claude:model`, `gemini:model`, `openai:model` (OpenAI / Gemin

## 星数曲线

```mermaid
xychart-beta
    title "lazy-robotics/RSS-Stage1-Audit 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-26"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-14 3 → 2026-12-26 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `4c09fa8b263d` · [字段定义](../../DATASET.md)*
