# tastyeffectco/sandboxd

⭐ 1,016 · Go · MIT · 推送 2026-12-27 · [GitHub](https://github.com/tastyeffectco/sandboxd) · [官网](https://sandboxd.io/) · 组织维护

**自托管 AI agent 团队平台：沙箱中构建并运行真实应用**

一个开源（MIT）自托管的 AI 应用构建与 agent 运行平台：用户在 Home 聊天中下达任务，由 Hermes、OpenClaw、OpenMausBot 等常驻 agent 按计划执行（浏览网页、Telegram 通知、定时任务），编码 agent 在隔离容器沙箱中生成应用并提供实时预览 URL。单个 Go 程序驱动 Docker，用 Traefik 提供链接、SQLite 存状态，每个应用一个加固容器，任务可检查点回滚。桌面端一键安装，Linux/服务器一条命令自托管，另提供 /v1 HTTP API 供二次开发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 编码 agent 在私有沙箱构建应用，实时预览且每步可回滚
- 常驻 agent 支持定时任务、网页浏览与 Telegram 通知
- 自带 API 密钥保险库与本地语音听写（录音不离开本机）
- 全部功能为 /v1 HTTP 调用，可运行多租户沙箱环境

## 适用场景

- 让 agent 定时盯机票价格并推送通知
- 用一句话生成待办、习惯追踪等自用小应用
- 在自有服务器上为用户提供每个独立的预览环境
- 一键安装 Excalidraw 等开源应用自用

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L37: Chatbots answer and forget. sandboxd's agents **keep working**: they remember
> L151: sandboxd is also an **engine you can build on**. Everything the console does is a
> L67: 3. **Apps when you need them.** A coding agent builds each app in a private

## 星数曲线

```mermaid
xychart-beta
    title "tastyeffectco/sandboxd 星数(近 15 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-15", "2026-12-16", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 1002 --> 1016
    line [1003, 1004, 1005, 1006, 1005, 1007, 1011, 1010, 1011, 1012, 1013, 1012, 1013, 1015, 1015]
```

2026-11-28 1,003 → 2026-12-27 1,015（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `8408fb553e37` · [字段定义](../../DATASET.md)*
