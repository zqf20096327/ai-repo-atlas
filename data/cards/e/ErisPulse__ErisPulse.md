# ErisPulse/ErisPulse

⭐ 67 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/ErisPulse/ErisPulse) · [官网](https://www.erisdev.com) · 组织维护 · 中文 README

**多平台机器人框架：一次编写，部署到 15+ 聊天平台**

基于 OneBot12 标准接口的事件驱动异步机器人框架，业务代码一次编写，由适配器层屏蔽 QQ、Telegram、Kook、Yunhu、微信公众号等平台差异。核心机制包括事件总线与中间件链、五类事件处理器、插件热插拔与热重载、链式发送 DSL（SendDSL）、多轮对话状态管理，以及按平台/Bot/会话三维权限控制。提供安装脚本、Docker 镜像、Dashboard 管理面板、epsdk CLI 脚手架与模块市场。AI 能力体现为自然语言生成模块的 AI Builder 生态模块。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 适配器层将各平台原生协议转换为 OneBot12 标准事件，支持 15+ 平台
- 插件热插拔与保存即生效的热重载
- SendDSL 链式发送：@、回复、重试、超时、批量一行完成
- AI Builder：以自然语言描述生成可用模块

## 适用场景

- 用同一套业务代码接入 QQ、Telegram、Discord 等多个聊天平台
- 通过 Dashboard 管理面板可视化运维机器人
- 开发可热插拔的机器人插件模块
- 在聊天场景中管理服务器（MyServer 模块）

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L9: A modular, asynchronous bot framework based on the OneBot12 standard interface, event-driven. Business code is writt
> L56: Describe requirements in natural language, directly generate usable modules
> L75: - The **Adapter Layer** converts native protocols from each platform into OneBot12 standard events, so business mod

## 星数曲线

```mermaid
xychart-beta
    title "ErisPulse/ErisPulse 星数(近 5 点)"
    x-axis ["2026-11-19", "2026-11-23", "2026-12-04", "2026-12-12", "2026-12-18"]
    y-axis "stars" 63 --> 68
    line [64, 65, 66, 67, 67]
```

2026-11-19 64 → 2026-12-18 67（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ac7d407ec982` · [字段定义](../../DATASET.md)*
