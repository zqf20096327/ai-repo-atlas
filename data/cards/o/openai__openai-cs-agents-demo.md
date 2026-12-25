# openai/openai-cs-agents-demo

⭐ 6,644 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/openai/openai-cs-agents-demo) · 组织维护

**基于 OpenAI Agents SDK 的客服多智能体演示应用**

由 OpenAI 维护的客服场景演示项目，分两部分：Python 后端用 Agents SDK 实现多智能体编排，Next.js 前端用 ChatKit 提供聊天界面与编排过程可视化。内置分流、航班信息、改签退票、选座、FAQ、行李、赔偿七个专用智能体，演示改座、取消、误机改签与补偿等流程，并带输入护栏（相关性检查与越狱防护）。需自备 OpenAI API key，后端无用户账号与生产鉴权，仅限私有部署使用示例数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 七个客服专用智能体：分流、航班、改签退票、选座、FAQ、行李、赔偿
- ChatKit 聊天界面与 Runner Output 编排过程可视化
- 输入护栏：相关性检查与越狱/提示注入防护
- 会话存于后端内存，可配置 SQLite 跨 worker 共享

## 适用场景

- 学习 OpenAI Agents SDK 的多智能体交接（handoff）编排方式
- 参考客服场景的智能体工具与护栏实现
- 在私有环境演示基于真实 API 的客服对话流程

## 场景标签

`多智能体` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L7: This repository contains a demo of a Customer Service interface built on top of the OpenAI Agents SDK.
> L11: 1. A Python backend that handles the agent orchestration logic, implementing the Agents SDK customer service exampl
> L13: 2. A Next.js UI allowing the visualization of the agent orchestration process and providing a chat interface. It us

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-cs-agents-demo 星数(近 21 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 6613 --> 6646
    line [6615, 6617, 6618, 6620, 6619, 6617, 6620, 6621, 6622, 6626, 6627, 6628, 6630, 6632, 6635, 6636, 6639, 6640, 6643, 6644, 6644]
```

2026-11-18 6,615 → 2026-12-25 6,644（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `0a8059d8d8d5` · [字段定义](../../DATASET.md)*
