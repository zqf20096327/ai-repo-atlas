# Smana/runlore

⭐ 23 · Go · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/Smana/runlore) · 个人维护

**自学习的 SRE agent：调查事故并沉淀根因知识库**

开源 SRE agent，读取集群、指标、日志与网络流进行事故调查，向 Slack/Matrix 发布带置信度评分的根因结论，默认只读、写操作仅通过人工评审的 Git PR。每次调查在用户自有 Git 仓库开 PR 形成知识库条目，同类事故再次发生时直接召回已有答案（2 次模型调用对比完整调查的 6 次），召回需经结构匹配、领先幅度与对抗校验三道门槛。以单个 Go 二进制运行于集群内，Helm 部署，模型自选。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 事故调查产出带置信度评分的根因结论与证据链
- 每次调查开 PR 沉淀知识库，同类事故即时召回
- 召回设三道门槛（结构匹配/领先幅度/对抗校验），失败则回退完整调查
- 支持 MCP server/client，可接入任意 MCP 工具服务器

## 适用场景

- Kubernetes 集群事故的自动根因分析并推送 Slack
- 把事故处理经验沉淀为团队自有知识库
- 通过 Alertmanager/PagerDuty 触发自动调查

## 场景标签

`工作流自动化` `知识库管理` · 领域:效率与自动化

## 证据(README 行号)

> L5: **An open-source SRE agent that investigates incidents — and remembers what it learns.**
> L18: RunLore is an open-source SRE agent that investigates any incident — *what changed? what's wrong?*
> L104: The autonomous *alert → RCA → chat* loop is a commodity. What isn't: a knowledge base that

## 星数曲线

```mermaid
xychart-beta
    title "Smana/runlore 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-12-07", "2026-12-22", "2026-12-26", "2026-12-27"]
    y-axis "stars" 19 --> 24
    line [20, 21, 22, 23, 23]
```

2026-11-28 20 → 2026-12-27 23（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `3421b7772042` · [字段定义](../../DATASET.md)*
