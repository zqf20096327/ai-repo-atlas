# microsoft/ResearchStudio

⭐ 3,902 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/microsoft/ResearchStudio) · [官网](https://aka.ms/ResearchStudio) · 组织维护 · 中文 README

**面向科研人员的全流程 AI 合著技能集：从研究方向到发表物**

微软发布的一组 agent 技能集合，覆盖研究生命周期两个阶段：ResearchStudio-Idea 将欠明确的研究方向转化为可实施、可经评审的 idea 卡（基于从 ICLR/ICML/NeurIPS 大规模投稿语料归纳的实证分类体系）；ResearchStudio-Reel 将完成的论文 PDF 转化为出版所需的可打印海报、解说视频、双语博客与交互式 reel。技能运行在 Claude Code、Codex、QwenPaw、Qoder 之上，另含 pptx2video（可不用 LLM 直接跑 CLI）。安装需 conda/uv 环境、Python≥3.10 及 API key。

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

- IdeaSpark 端到端生成 reviewer-defensible 的 idea 卡，保留并逐阶段引用完整用户查询
- Reel 流水线从论文 PDF 生成海报、解说视频、双语博客与交互式 reel
- pptx2video 可开源独立使用，支持无 LLM 的 CLI 运行方式
- 技能可在 Claude Code、Codex、QwenPaw、Qoder 四种运行环境上运行

## 适用场景

- 把一个模糊的研究方向打磨成可实施的研究想法
- 论文录用后批量产出海报、宣讲视频与博客等传播物料
- 将编辑好的 PPT 幻灯片转成带动画与字幕的解说视频

## 场景标签

`视频生成` `科研工具` · 领域:内容生成

## 证据(README 行号)

> L3: > Our AI co-author, from research problem to final publication.
> L11: ResearchStudio is a collection of skills covering the **entire research lifecycle** — from an under-specified resea
> L12: The skills run on Claude Code, Codex, QwenPaw, and Qoder.

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/ResearchStudio 星数(近 26 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 3312 --> 3955
    line [3438, 3451, 3462, 3475, 3365, 3554, 3602, 3613, 3622, 3628, 3638, 3654, 3672, 3702, 3724, 3738, 3747, 3755, 3766, 3803, 3820, 3839, 3851, 3866, 3882, 3902]
```

2026-10-30 3,438 → 2026-12-03 3,902（+464）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `ba5f86135989` · [字段定义](../../DATASET.md)*
