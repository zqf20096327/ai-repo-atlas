# Miragon/design-iq

⭐ 11 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Miragon/design-iq) · [官网](https://design.miragon.ai) · 组织维护

**给团队提供基于 Git 的实时协作建模工作区，AI 经 MCP 参与编辑**

designIQ 是一个 Git-native 协作建模平台：BPMN、DMN、Wardley Maps、Team Topologies、Event Storming、Context Maps、Value Chains 和 Markdown 每个模型都是仓库里的一个文件，通过 Yjs（Hocuspocus）在浏览器与 VS Code 中实时同步编辑；发布即一键开 PR，治理依托 git provider 的 CODEOWNERS 与分支保护。AI 助手经 MCP 端点读取、检查并编辑同一份实时模型，另有只读 MCP server（npx 可运行）与可导出的 skill 包。提供 Docker 镜像、Compose 参考与源码运行方式（Node >= 23.6）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器与 VS Code 实时协作建模，模型即仓库文件
- AI 经 Live Host 的 /mcp 端点读写实时模型，人可看到 AI 作为协作者
- 只读 MCP server 可对任意 checkout 运行（stdio + Streamable HTTP）
- 发布即 PR：合并即审批，治理留在 git provider

## 适用场景

- 团队在浏览器中实时共建 BPMN 流程与 DMN 决策模型
- 让 Claude Code 等助手读取并讲解仓库中的架构模型
- 以 PR 流程评审和合并模型变更实现治理
- 自托管整个建模平台于自有基础设施

## 场景标签

 · 领域:软件工程/架构与流程建模

## 证据(README 行号)

> L7: designIQ is a Git-native workspace where teams model their business and their architecture
> L13: where engineering already works. AI assistants join through MCP: they read the same live
> L43: - **AI joins in**: agents read, check and edit the live models of every notation through

## 星数曲线

```mermaid
xychart-beta
    title "Miragon/design-iq 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-13", "2026-12-20", "2026-12-30", "2027-01-02"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 11, 11]
```

2026-12-04 10 → 2027-01-02 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `964580d21514` · [字段定义](../../DATASET.md)*
