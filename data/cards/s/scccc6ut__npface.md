# scccc6ut/npface

⭐ 92 · TypeScript · MIT · 推送 2026-11-26 · [GitHub](https://github.com/scccc6ut/npface) · [官网](https://scccc6ut.github.io/npface/) · 个人维护 · 中文 README

**给 AI Agent 用的可表情 SVG 头盔头像组件库**

面向 AI Agent 前端界面的表情头像库：以纯 SVG/DOM 渲染头盔形象，通过两只眼睛、面罩与微小头部动作表现 13 种状态（思考、检索文档、网页搜索、执行、等待输入、出错等），表达式全部为数据文件并与渲染器分离。零依赖、约 14 KB gzip，提供 React 绑定包与 CDN 直引方式，支持 7 种内置脸型与自定义形状/状态注册。后端只需随事件发送状态名即可驱动动画，并内置离屏暂停与减少动效偏好支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 种语义状态驱动表情，未知状态名自动回退 idle
- 零依赖纯 SVG/DOM 核心 + React 绑定包（npface-react）
- 7 种内置脸型，支持自定义形状与自定义状态注册
- 后端仅需发送状态名（SSE/WebSocket）即可驱动动画

## 适用场景

- 为 AI Agent/聊天助手界面添加反映工作状态的动画头像
- Agent 通过 SSE/WebSocket 推送状态，前端实时显示 thinking/working/error 等
- 为不同角色（客服/安全/运营）配置不同头盔形状的头像

## 场景标签

 · 领域:前端组件/UI

## 证据(README 行号)

> L4:  表情头盔 · 会表情的 AI 员工头像 An expressive, zero-dependency SVG helmet avatar for AI agents.
> L193: ### Wiring it to an AI agent

## 星数曲线

```mermaid
xychart-beta
    title "scccc6ut/npface 星数(近 5 点)"
    x-axis ["2026-10-27", "2026-10-29", "2026-11-06", "2026-11-08", "2026-11-29"]
    y-axis "stars" 90 --> 93
    line [91, 92, 91, 92, 92]
```

2026-10-27 91 → 2026-11-29 92（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `27009336c097` · [字段定义](../../DATASET.md)*
