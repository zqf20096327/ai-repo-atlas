# joshspeagle/aparture

⭐ 20 · JavaScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/joshspeagle/aparture) · [官网](https://joshspeagle.com/aparture/) · 个人维护

**为科研人员生成每日 arXiv 论文简报的 LLM 工具**

用户用自然语言描述自己的研究方向，每次运行筛选当日 arXiv 论文列表，全文读取匹配度最高的论文并生成一份汇总简报；简报中的每条引用都对照输入论文核验以防编造，并支持用户反馈触发研究档案的修订建议。提供两种运行方式：本地 Web 应用（自备 provider API key），或作为 Agent Skill 在 Claude Code/Antigravity/OpenAI Codex 内以无头模式运行，输出自包含的 briefing.html，还可生成 Gemini Notebook 播客。原始用途为 cs/stat/astro-ph 分类个人论文监控。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按用户研究描述筛选每日 arXiv 论文并全文精读
- 简报引用逐条对照输入论文核验，防止编造参考文献
- 支持反馈机制：记录误判后自动提出研究档案修订建议
- 可作 Agent Skill 在 Claude Code、Antigravity、OpenAI Codex 内无头运行

## 适用场景

- 每日自动生成贴合自己研究方向的 arXiv 简报
- 在 Claude Code 等代理环境中定时运行论文监控管线
- 个人研究者替代手工刷 arXiv 列表的流程

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5: Aparture exists so a researcher can stop skimming the arXiv without worrying about missing relevant papers. You desc
> L7: Aparture renders a daily briefing with an executive summary, thematic synthesis, and claim-checked paper cards.

## 星数曲线

```mermaid
xychart-beta
    title "joshspeagle/aparture 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-23 20 → 2026-12-22 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `5ac331177d73` · [字段定义](../../DATASET.md)*
