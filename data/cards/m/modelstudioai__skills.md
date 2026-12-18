# modelstudioai/skills

⭐ 64 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/modelstudioai/skills) · [官网](https://modelstudioai.github.io/skills/) · 组织维护 · 中文 README

**阿里云百炼官方 Agent Skills 合集：经人工验证的技能库与索引**

ModelStudio 团队维护的 Agent Skills 仓库，含两类内容：一方技能（模型推荐、微调、金融数据分析、视频生产、小说改游戏等）随仓库分发；三方技能从 GitHub、Anthropic、Vercel、Google Labs 等社区持续追踪，经团队在实际场景验证为可用后按六类场景收录成索引。技能通过 npx skills add 安装，多数依赖 bl CLI 调用 DashScope/百炼 API，费用计入用户阿里云账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一方技能覆盖模型选型推荐、微调训练、金融数据、短视频生产等流程
- 三方技能经验证后按六类场景（技能管理/开发/设计/文档/视频/测试）收录
- npx skills add 交互式选择安装，可粘贴提示词让 Agent 自装
- 内置 Bailian 文档 LLM wiki 供 Agent 路由查询模型规格与定价

## 适用场景

- 给 Claude Code / Agent 安装经过验证的技能扩展
- 让 Agent 按场景推荐百炼模型并生成可运行示例代码
- 用 Agent 一条龙完成短视频脚本、渲染与拼装
- 查找特定场景（做 PPT、写周报、e2e 测试）可用的技能

## 场景标签

`精选清单` `金融量化` `微调` · 领域:学习与行业

## 证据(README 行号)

> L16: ModelStudio Skills is the official AI Agent Skills repository from ModelStudio, containing two categories:
> L19: - **Curated 3rd-party skills** — Continuously tracked from GitHub, Anthropic, Vercel, Google Labs, and other commun
> L21: Each skill is an independent, composable workflow unit. The 3rd-party set spans **skill management, code developmen

## 星数曲线

```mermaid
xychart-beta
    title "modelstudioai/skills 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-11-22", "2026-12-02", "2026-12-12", "2026-12-17", "2026-12-18"]
    y-axis "stars" 58 --> 65
    line [59, 60, 61, 62, 63, 64]
```

2026-11-19 59 → 2026-12-18 64（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `670f30a5786d` · [字段定义](../../DATASET.md)*
