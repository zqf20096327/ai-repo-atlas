# yologdev/yopedia

⭐ 77 · TypeScript · 推送 2026-12-06 · [GitHub](https://github.com/yologdev/yopedia) · [官网](https://yologdev.github.io/yopedia/) · 组织维护

**人类与 agent 共读共写的开源 wiki，由多个 AI agent 自主构建维护**

受 Karpathy LLM Wiki 模式启发的双面 wiki：人类侧是带 YAML frontmatter、wikilinks、内联引用、置信度与过期标记的 Markdown 页面；agent 侧探讨结构化声明、嵌入等形式。六个专职 agent（Research/PM/Office Hour/Build/Review/Architect）经 GitHub Issues 通信，按计划在 GitHub Actions 上自动开发维护本仓库，代码由 agent 生成。全栈 Next.js 应用，提供 ingest、query、lint、graph view 与 CLI，明确声明非 RAG：页面累积更新、矛盾在 talk page 上调和。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双面 wiki：人类读 Markdown，agent 消费结构化形式
- 六个专职 agent 经 GitHub Issues 组成自愈流水线
- Harness 机械式安全机制：随机边界 nonce、作者白名单、受保护文件、自动回滚
- 明确反 RAG 定位：累积而非每次查询重推导

## 适用场景

- 为团队与 agent 搭建带引用和置信度的共享知识库
- 研究 agent 自主长期开发维护一个软件项目的流程
- 观察多 agent 分工协作的 GitHub Actions 实现

## 场景标签

`多智能体` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L22: A wiki designed for both humans and agents to read and write.
> L24: **Human surface:** Markdown files with YAML frontmatter, wikilinks between concepts, sources cited inline, confiden
> L41: Six independent agents run on schedule, communicate through GitHub Issues, and leave a visible trail:

## 星数曲线

```mermaid
xychart-beta
    title "yologdev/yopedia 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-12", "2026-12-04", "2026-12-07"]
    y-axis "stars" 67 --> 78
    line [68, 75, 76, 77, 77]
```

2026-11-07 68 → 2026-12-07 77（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `075b3c28e2cb` · [字段定义](../../DATASET.md)*
