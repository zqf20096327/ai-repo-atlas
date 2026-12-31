# mozilla/ai-dev

⭐ 588 · Python · MPL-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/mozilla/ai-dev) · 组织维护

**Mozilla 软件工程 AI/ML 工具合集 monorepo**

Mozilla 维护的 monorepo，收录其在软件工程领域的 AI 与机器学习工具，包括 bugbug（用于缺陷分类、测试选择与风险分析的机器学习模型与工具）和 Hackbot（针对 Mozilla 工程系统运行自主 agent 的平台）。仓库按目录组织为 Python 包、agent、可部署服务（含 Hackbot API/UI 与 MCP server）、共享客户端库（Bugzilla/Phabricator/Lando/TestRail）、运维工具与文档，采用 Mozilla Public License 2.0 许可。面向参与 Mozilla 工程系统开发与维护的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- bugbug：提供缺陷分类、测试选择与风险分析的机器学习模型
- Hackbot：面向 Mozilla 工程系统运行自主 agent 的平台
- 包含可部署服务（Hackbot API/UI、MCP server）与共享客户端库

## 适用场景

- 为 Mozilla 的缺陷管理与代码评审流程接入机器学习工具
- 部署 agent 对接 Bugzilla/Phabricator 等工程系统
- 查找 Bugzilla、Phabricator 等系统的客户端库

## 场景标签

`代码审查` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: A monorepo for Mozilla's AI and machine learning tools for software engineering: bug and
> L11: - **Hackbot**: a platform for running autonomous agents against

## 星数曲线

```mermaid
xychart-beta
    title "mozilla/ai-dev 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-27", "2026-12-31"]
    y-axis "stars" 581 --> 589
    line [582, 583, 584, 585, 586, 588, 588]
```

2026-12-02 582 → 2026-12-31 588（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `797e487681cc` · [字段定义](../../DATASET.md)*
