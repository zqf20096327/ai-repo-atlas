# openagents-org/openagents

⭐ 4,558 · TypeScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/openagents-org/openagents) · [官网](https://openagents.org) · 组织维护

**把 Claude Code、Codex 等 agent 接入同一协作工作区**

开源工作区项目，用户将已在使用的 AI coding agent（Claude Code、Codex、OpenCode 等数十种）接入线程式协作空间，支持线程内 @agent 交互、共享浏览器、发布前审批、定时例程、Issue 与实验性 Workflow、移动端查看。通过设备配对码在本地机器安装连接器 CLI（agn），也可使用托管工作区或自托管；提供 npm 包与 Python SDK 用于脚本管理和多 agent 网络构建。移动端应用支持 iOS/Android。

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

- 支持接入 30+ 种 coding agent（Claude Code、Codex、OpenCode 等）
- 线程协作：共享浏览器、发布审批、例程调度、Issue/Workflow
- agn CLI 设备配对与 agent 连接，支持导入本地既有会话
- 提供 Python SDK（openagents-sdk）与 npm 连接器包

## 适用场景

- 让团队在一个线程里与多个 coding agent 协作并审批变更
- 把客户反馈巡检等请求转为定时例程
- 通过手机查看和回复 agent 任务结果
- 自托管团队工作区接入自有 agent 运行时

## 场景标签

`多智能体` `编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L57: 2. **Connect your first agent.** Already using Claude Code, Codex, or OpenCode? Choose **Connect Agent → From your 
> L89: Use the OpenAgents Launcher to connect AI coding agents running on your computer or a server. Cloud agents can join
> L112: |Manage agents from a script or integrate an agent runtime|Agent connector · npm package · Runtime adapters|

## 星数曲线

```mermaid
xychart-beta
    title "openagents-org/openagents 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 4397 --> 4572
    line [4411, 4416, 4423, 4432, 4436, 4439, 4442, 4447, 4453, 4461, 4469, 4470, 4473, 4480, 4495, 4503, 4510, 4514, 4517, 4525, 4536, 4541, 4544, 4551, 4558, 4558]
```

2026-11-17 4,411 → 2026-12-16 4,558（+147）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `e951d9f5503c` · [字段定义](../../DATASET.md)*
