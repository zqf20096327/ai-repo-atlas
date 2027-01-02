# GigaDuckAI/conduck

⭐ 41 · Swift · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/GigaDuckAI/conduck) · [官网](https://conduck.com) · 个人维护

**开源 iOS/Mac 语音聊天客户端，连接 AI 代理与模型服务器**

Conduck 是面向 Apple 平台（iPhone/iPad/Mac/Apple Watch/CarPlay）的开源语音与聊天客户端，让用户与自建的 AI 代理、脚本、服务对话。接入方式包括 OpenAI 兼容服务器地址、OpenRouter 托管模型或自建 adapter。Coordinator 功能为每条消息建议一个连接，各任务保留独立历史；设备直连所配置的服务，无官方账户或中继。个人免费使用，组织使用 App Store 版需另行协议；要求 OS 26.5+，Mac 需 Apple silicon。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 OpenAI 兼容服务器、OpenRouter 与自建 adapter 三种接入方式
- Coordinator 按消息建议连接，任务各自保留历史，可跳过路由
- 跨 iPhone/iPad/Mac/Apple Watch/CarPlay，对话可跨设备接续
- 无账户、无中继、无追踪，设备直连所配服务

## 适用场景

- 在手机上语音询问 Mac 上编码代理的测试结果
- 查看 3D 打印队列或温室传感器等自建服务的状态
- 在 CarPlay/Watch 上继续与同一组代理的对话

## 场景标签

`AI 助手` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L4:  Open-source voice and chat for AI agents, models and your own tools.
> L26: - **Connect a server.** Use an OpenAI-compatible server address or a setup code.
> L46: Open `Conduck/Conduck.xcodeproj` in Xcode 26.5+ and run **Conduck**. Unsigned simulator builds can’t save keys. Run

## 星数曲线

```mermaid
xychart-beta
    title "GigaDuckAI/conduck 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-17", "2027-01-02"]
    y-axis "stars" 39 --> 42
    line [40, 41, 41]
```

2026-12-04 40 → 2027-01-02 41（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `351f2c9594c1` · [字段定义](../../DATASET.md)*
