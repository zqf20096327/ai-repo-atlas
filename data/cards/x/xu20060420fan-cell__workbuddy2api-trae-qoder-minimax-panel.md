# xu20060420fan-cell/workbuddy2api-trae-qoder-minimax-panel

⭐ 189 · Go · MIT · 推送 2026-12-13 · [GitHub](https://github.com/xu20060420fan-cell/workbuddy2api-trae-qoder-minimax-panel) · [官网](https://xspirt.online/portal/resource/workbuddy2api-panel/) · 个人维护 · 中文 README

**多平台 AI 账号池的 OpenAI 兼容网关与自托管管理面板**

自托管网关与 Web 面板，把 WorkBuddy、CodeBuddy、Trae、Qoder、MiniMax、豆包、华为云 CodeArts 等平台的个人账号统一为 OpenAI 兼容 API，支持聊天补全、Responses 接口与 SSE 流式响应。核心机制包括账号池轮转、一键切号、会话粘性、冷却与熔断，并执行每日签到、保活与成长任务领取；也可接入 Google Gemini 官方 API Key。仅限本人有权使用的账号，不涉及共享号池。提供发行版二进制、Docker Compose 与源码三种运行方式，凭据均保存在本机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多平台账号统一为 OpenAI 兼容网关（chat/completions、Responses、SSE 流式）
- 账号池轮转、会话粘性、冷却与熔断
- 全平台每日签到、保活与成长任务一键完成
- 自托管设计，凭据与会话保存在本机

## 适用场景

- 把多个 coding 助手账号聚合成一个 OpenAI 兼容接口供本地客户端调用
- 用 Web 面板管理多账号的签到与积分任务
- 在本地部署替代第三方中转服务，凭据不出本机

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: 一个自托管的账号管理面板和 OpenAI 兼容网关。用 Web 面板管理自己的 WorkBuddy、CodeBuddy、Trae、Qoder、MiniMax、豆包和华为云 CodeArts 账号，也可以接入 Google Gemin
> L49: - 网关提供聊天补全、Responses 和模型列表，支持 SSE 流式响应。账号池支持轮转、会话粘性、冷却与熔断。

## 星数曲线

```mermaid
xychart-beta
    title "xu20060420fan-cell/workbuddy2api-trae-qoder-minimax-panel 星数(近 23 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 131 --> 194
    line [136, 140, 141, 143, 146, 151, 154, 155, 156, 159, 163, 166, 167, 169, 171, 175, 178, 181, 184, 185, 186, 187, 189]
```

2026-11-27 136 → 2026-12-26 189（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `74deea35ce33` · [字段定义](../../DATASET.md)*
