# Edge-AI-HQ/proactive-assistant

⭐ 85 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/Edge-AI-HQ/proactive-assistant) · [官网](https://proactive-ai-web-prod.fly.dev/) · 组织维护 · 中文 README

**面向个人的主动式 AI 助手：后台构建记忆并主动推送建议卡片**

开源个人 AI 项目，后台连接用户已有的应用与设备，将原始数据投影为仅追加的事件日志并蒸馏为个人画像，由生成型 agent 决定何时产出带上下文与建议动作的主动卡片。agent 可搜索记忆、运行云端 Python、驱动浏览器并调用已连接应用，副作用操作需用户批准。后端为 Python uv 工作区的三个 FastAPI 服务，模型调用统一经 LiteLLM 可按配置换供应商；前端共享 TypeScript 层支撑 React、Electron 与 Expo 三端。内存检索在线路径无 LLM 调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 生成型 agent 在后台产出带 why-now 上下文与来源的主动卡片
- 三层记忆架构（raw→events→portrait），在线检索路径无 LLM
- Gmail、Calendar、Slack、GitHub、Notion 等 12 种连接器（经 Composio）加 iOS 本机信号
- agent 运行时为不可信进程，使用短时效 Ed25519 签名令牌访问受信 API

## 适用场景

- 整合邮箱、日历、Slack 等数据源获得主动提醒卡片
- 通过对话让 agent 代为搜索记忆、跑代码、操作已连接应用
- 自托管部署一套个人 AI 助手（web/macOS/iOS）

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L14: PIN AI is an open-source personal AI that works for you in the background. It connects to the apps and devices you 
> L21: - **Proactive cards.** A generator agent looks at what changed in your world and decides whether anything deserves 
> L25: - **Web, macOS and iOS.** One shared TypeScript layer powers a React web app, an Electron desktop shell and an Expo

## 星数曲线

```mermaid
xychart-beta
    title "Edge-AI-HQ/proactive-assistant 星数(近 14 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 1 --> 92
    line [8, 11, 14, 23, 33, 48, 63, 68, 77, 82, 83, 84, 85, 85]
```

2026-11-19 8 → 2026-12-11 85（+77）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `8e5f9b6aa25c` · [字段定义](../../DATASET.md)*
