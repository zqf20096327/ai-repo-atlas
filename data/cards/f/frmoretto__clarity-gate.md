# frmoretto/clarity-gate

⭐ 37 · Python · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/frmoretto/clarity-gate) · [官网](https://clarity-gate.org) · 个人维护

**为进入 LLM/RAG 的文档做认知质量校验的协议**

Clarity Gate 是一套预摄取（pre-ingestion）文档校验协议：在文档进入 RAG 知识库前，按 9 个校验点检查声明是否正确标注不确定性（假设/预测/未验证数据），自动补写缺失的不确定性标记，输出标注后的 CGD 文档。对无法自动核验的声明，通过两轮 HITL 流程路由给人工确认。以 Claude Skill 形式分发，也提供 OpenAI Codex/Copilot 目录格式与人工校验清单；作者明确声明只校验形式而非真伪。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 点校验：假设/事实标注、不确定性标记强制、隐含假设显性化等
- 两轮 HITL 验证：区分快速确认与需真实核验的声明
- 提供 Claude.ai/Desktop/Code、OpenAI Codex、GitHub Copilot 多平台 Skill 安装方式
- Verify 与 Annotate 两种模式，输出 Clarity-Gated Document (CGD)

## 适用场景

- 把草稿、会议记录、工单等语料导入 RAG 前做认知质量把关
- 给团队文档批量补写不确定性标记，避免模型把预测当事实转述
- 对文档中的定价、统计等外部可核验声明路由人工复核

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L7: **Open-source pre-ingestion verification for epistemic quality in RAG systems.**
> L36: Clarity Gate is an **open-source pre-ingestion verification system** for epistemic quality.
> L61: - Your RAG corpus includes **drafts, docs, tickets, meeting notes**, or user-provided content

## 星数曲线

```mermaid
xychart-beta
    title "frmoretto/clarity-gate 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 36 --> 38
    line [37, 37]
```

2026-11-25 37 → 2026-12-24 37（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `d712cbee499b` · [字段定义](../../DATASET.md)*
