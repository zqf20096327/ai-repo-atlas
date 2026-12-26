# ACHultman/wanderlust

⭐ 60 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ACHultman/wanderlust) · [官网](https://wanderlust.hultman.dev/) · 个人维护

**对话驱动地图的旅行演示应用：询问地点即移动地图并落标记**

对 OpenAI 2023 DevDay Wanderlust 演示的复刻，基于 Responses API 构建，通过 update_map 与 add_marker 工具让模型输出驱动 Mapbox 地图。关键机制：模型不可用时切换到手动录制的回放模式并明确标注；每日 CI 端到端检查线上站点并自动开 issue；带消息长度、速率与每日预算限制。需 Node 22.12+ 与 Mapbox token，OpenAI key 可选。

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

- Responses API 流式工具调用：update_map/add_marker 移动地图与落标记
- 模型后端不可用时进入回放模式，录制内容经同一工具链路执行并标注 'Recording, not live AI'
- 每日 GitHub Actions 端到端健康检查，失败自动开 issue
- 同一工具通过 MCP server 暴露给 MCP 客户端

## 适用场景

- 体验对话控制地图交互的 LLM 工具调用演示
- 参考生产环境的健康检查与降级回放设计
- 参考公共 LLM 应用的速率限制与预算控制方案

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L6: A chat next to a map. Ask about a place and the assistant moves the map there and drops markers on the things it men
> L97: - **Responses API.** `app/api/chat/route.ts` streams the reply, runs the model's tool calls as they arrive, sends t
> L104: You need Node 22.12 or newer and a Mapbox access token. An OpenAI API key is optional: without one the app runs in

## 星数曲线

```mermaid
xychart-beta
    title "ACHultman/wanderlust 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 59 --> 61
    line [60, 60]
```

2026-12-25 60 → 2026-12-26 60（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `f10fdd2e8a66` · [字段定义](../../DATASET.md)*
