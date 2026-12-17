# yeahhe365/Prisma

⭐ 335 · TypeScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/yeahhe365/Prisma) · [官网](https://prisma-8yz.pages.dev/) · 个人维护 · 中文 README

**面向 Gemini/OpenAI 兼容模型的可视化多智能体推理应用**

Prisma 是一个基于 React 19 + TypeScript + Vite 6 的纯前端实验性应用，将用户问题动态分解为子任务，分派给多个 AI 专家角色按 Manager→Experts→Synthesis 工作流并行处理，并提供节点图展示推理状态、专家内部独白查看、分阶段思考预算设置与多会话管理（IndexedDB 本地存储）。用户需自行配置 Gemini API 或 OpenAI 兼容 API 模型；Docker 部署时由容器内 Node 服务代理 API 请求以规避 CORS。当前自省循环最多 2 轮专家执行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Manager 规划、专家池并行执行、最多 2 轮自省修正的多智能体架构
- 推理过程节点图可视化，可查看专家内部独白与草稿输出
- 规划/执行/综合三阶段独立思考预算设置（Minimal–High）
- Docker 部署提供 /custom-api 本地代理，规避浏览器 CORS 限制

## 适用场景

- 将复杂问题分解给多个专家角色并行推理并查看全过程
- 通过自定义 Base URL 反向代理接入模型 API
- 本地浏览器中管理多个推理会话与偏好设置

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  面向 Gemini 与 OpenAI 兼容模型的可视化深度多智能体推理引擎
> L26: 它引入了 **"深度多智能体推理 (Deep Multi-Agent Reasoning)"** 架构，将复杂的用户问题动态分解为子任务，分派给专门的 AI 专家角色并行处理。用户可以实时观看 AI 如何通过 **Manager（

## 星数曲线

```mermaid
xychart-beta
    title "yeahhe365/Prisma 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-28", "2026-11-30", "2026-12-07", "2026-12-10", "2026-12-17"]
    y-axis "stars" 332 --> 338
    line [337, 336, 335, 333, 334, 335, 335]
```

2026-11-18 337 → 2026-12-17 335（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `e99d9f7f57ab` · [字段定义](../../DATASET.md)*
