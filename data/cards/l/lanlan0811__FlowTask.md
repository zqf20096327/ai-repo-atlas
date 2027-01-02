# lanlan0811/FlowTask

⭐ 9 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/lanlan0811/FlowTask) · [官网](https://lanlan0811.github.io/FlowTask-Web) · 个人维护 · 中文 README

**给 AI 编程开发者：本地优先的多 Agent 任务调度与验收交付中心**

简程 FlowTask 是 Windows 桌面端（Electron）的任务调度中心，把「想法→需求→任务树→外部 AI 执行→双层验收→问题闭环→交付门禁」串成可审计链路。自身不内置模型，业务数据存本机 SQLite；Trae CN、DSH、Codex 等外部 AI 通过本地 REST/MCP（8 个固定工具，stdio 或 Streamable HTTP）获取任务、上报进度并提交结果。人工复核与交付策略仅留给桌面界面，任务级与问题级双验收、审计回滚、FCVM 交付门禁构成核心机制。限制：仅支持 Windows 10/11 x64，Git 功能需本机安装 git。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任务树唯一工作结构，依赖未满足的子树自动跳过
- 8 个固定 MCP 工具供外部 AI 读写任务与验收证据
- 双层验收 + 人工复核边界：AI 不能伪造人工验收、不能定稿头脑风暴
- FCVM 交付门禁 fail-closed：必检项不全部通过不允许完成任务

## 适用场景

- 让多个 AI Agent 协同完成有验收标准的编程任务
- 需要对 AI 写入全程审计并可回滚的开发流程
- 头脑风暴阶段整理需求并按定稿快照批量生成任务

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L25: 简程 FlowTask 是一款本地优先的 Windows 桌面任务调度中心。它把「想法 → 需求 → 任务树 → 外部 AI 执行 → 双层验收 → 问题闭环 → 交付门禁」串成一条可审计、可回滚、可追溯的链路：你负责目标、决策与
> L123: FlowTask 提供本地 REST 与 MCP（`stdio` / Streamable HTTP）。MCP 固定为 8 个工具：
> L138: 在桌面端「MCP 配置」页可生成 `stdio` 与 Streamable HTTP 两种配置，并一键接入 Trae CN、DSH、Codex（ChatGPT）及其 `flowtask` Skill：

## 星数曲线

```mermaid
xychart-beta
    title "lanlan0811/FlowTask 星数(近 4 点)"
    x-axis ["2026-12-25", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 6 --> 10
    line [7, 8, 9, 9]
```

2026-12-25 7 → 2027-01-02 9（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `2ec6f5559a0e` · [字段定义](../../DATASET.md)*
