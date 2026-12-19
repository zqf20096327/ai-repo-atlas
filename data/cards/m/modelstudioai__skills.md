# modelstudioai/skills

⭐ 64 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/modelstudioai/skills) · [官网](https://modelstudioai.github.io/skills/) · 组织维护 · 中文 README

**面向 Model Studio 用户的 Agent Skills 官方集合与社区索引**

阿里云百炼/Model Studio 平台的官方 Agent Skills 仓库：一部分为按用例组织的最佳实践技能（模型选型推荐、API 健康排查、成本核算、微调部署、海报/视频生成、RAG 知识库、跨境电商分析等），另一部分为百炼团队核验过的社区技能索引。技能通过 Bailian CLI 的 bl skill add 命令或 npx skills add 从 GitHub 安装，由 Agent 代为调用 DashScope/百炼 API，费用计入用户阿里云账户；三个 bpc 成本类技能要求 Python 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按用例组织的官方技能：模型选型、可靠性运维、用量成本、微调部署、多模态内容、RAG、行业分析
- Bailian CLI 安装技能（bl skill add），也可经 npx skills add 从 GitHub 安装
- 含百炼团队核验的社区技能索引（AWESOME_SKILLS.md）
- 代码以 Apache-2.0 许可发布，维护方为阿里云百炼团队

## 适用场景

- 为任务找到并安装适配的 Model Studio 技能
- 排查 API 失败调用、限流与延迟问题
- 核算和分摊模型用量与账单
- 生成电商图、海报、视频等营销内容

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L3: **The official Agent Skills collection for Aliyun Model Studio (DashScope) AI Platform**
> L11: This repository includes Model Studio best practice Skills organized by use case and a curated index of community S

## 星数曲线

```mermaid
xychart-beta
    title "modelstudioai/skills 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-12-02", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 58 --> 65
    line [59, 60, 61, 62, 63, 64, 64]
```

2026-11-20 59 → 2026-12-19 64（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c446d4bd6afb` · [字段定义](../../DATASET.md)*
