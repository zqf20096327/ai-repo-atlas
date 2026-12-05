# yempik-ai/cowork-os

⭐ 55 · MIT · 推送 2026-10-29 · [GitHub](https://github.com/yempik-ai/cowork-os) · [官网](https://www.yempik.com/cowork-os) · 组织维护

**为 Claude Cowork 搭建可治理的 Markdown 公司大脑工作区**

由 Yempik 维护的开源 Markdown 工作区/流程层，供团队在 Claude Cowork 等读取文件的 AI agent 中运行业务工作。核心由目录约定、Project Instructions（系统提示：核查来源、区分事实与假设、结束任务时做工作状态更新）、知识转移访谈、结果导向任务工作流与 14 个定时任务模板组成，另含 Decision Radar、LinkedIn Growth OS、Pipeline 等模块。无独立运行时与后端，不是应用、自主 agent 平台或记忆引擎，所有状态以可读可编辑的 Markdown 落盘，对外操作仅生成草稿不自动执行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以纯 Markdown 组织决策、待解问题、项目状态、下一步行动与周期性例程
- Project Instructions 强制核查来源、区分事实/假设/建议并更新工作状态
- 14 个定时任务模板（如每日信号扫描、决策雷达、创始人日报）
- 知识转移访谈将个人隐性经验写入流程、规则与术语表

## 适用场景

- 团队用 Claude Cowork 承接营销、销售、网站等真实业务工作并保留可审计状态
- 通过访谈把老员工未成文的工作方法沉淀为公司知识库
- 用定时任务让每日/每周例行检查自动运行

## 场景标签

`工作流自动化` `知识库管理` · 领域:效率与自动化

## 证据(README 行号)

> L30: `cowork-os` is an open-source company brain workspace for Claude Cowork and file-reading AI agents, created by Yemp
> L44: There is no separate runtime or backend. The agent is Claude Cowork itself. cowork-os is what you load into the pro
> L51: The "multiple agents" are separate runs and sub-agents that coordinate through the shared files, not a fleet of ser

## 星数曲线

```mermaid
xychart-beta
    title "yempik-ai/cowork-os 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-15", "2026-11-20", "2026-11-23", "2026-12-05"]
    y-axis "stars" 52 --> 56
    line [54, 55, 53, 54, 55, 54, 55, 55]
```

2026-11-02 54 → 2026-12-05 55（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `ba1f7c87681c` · [字段定义](../../DATASET.md)*
