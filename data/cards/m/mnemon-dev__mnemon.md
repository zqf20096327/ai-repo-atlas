# mnemon-dev/mnemon

⭐ 816 · Go · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/mnemon-dev/mnemon) · [官网](https://mnemon.dev) · 组织维护 · 中文 README

**为 AI agent 提供跨会话持久记忆的本地工具**

Mnemon 是 Go 编写的记忆基础设施，含三个独立工具：Memory（跨会话保存/链接/召回知识，图结构含时间/实体/语义/因果边，本地网页浏览）、Index（本地会话与文档全文检索）、Horizon（带引用的版本化记录组织）。采用 LLM-Supervised 模式：宿主 LLM 做记忆判断，二进制负责存储、索引、检索等确定性计算。提供 npm/brew/go install 安装，并支持向十余种编码 agent 一键部署 skill 与生命周期 hooks。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- remember/link/recall 三原语构成意图原生记忆协议
- 宿主 LLM 做监督判断，二进制处理存储/图索引/检索/衰减
- mnemon web 提供本地知识图谱浏览界面
- 一条命令向 Claude Code/Cursor/OpenClaw 等十余种 agent 部署 hooks

## 适用场景

- 让编码 agent 记住跨会话的决策及其演变过程
- 检索本地历史会话与文档并核对原文
- 通过本地网页浏览 agent 累积的知识图谱

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L16:  Memory infrastructure for AI agents
> L36: Most memory tools embed their own LLM inside the pipeline. Mnemon takes a different approach: **your host LLM is th
> L26: |Memory · `mnemon`|Save, link and recall knowledge across sessions. Explore the memory graph in a local web browser

## 星数曲线

```mermaid
xychart-beta
    title "mnemon-dev/mnemon 星数(近 22 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-28", "2026-12-31"]
    y-axis "stars" 746 --> 822
    line [752, 753, 755, 756, 759, 761, 766, 770, 771, 773, 775, 776, 779, 780, 792, 795, 798, 800, 802, 805, 806, 816]
```

2026-12-01 752 → 2026-12-31 816（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `532027b2e799` · [字段定义](../../DATASET.md)*
