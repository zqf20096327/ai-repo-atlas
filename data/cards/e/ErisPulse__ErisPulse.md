# ErisPulse/ErisPulse

⭐ 66 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/ErisPulse/ErisPulse) · [官网](https://www.erisdev.com) · 组织维护 · 中文 README

**多平台机器人框架：一次编写，接入 QQ/Telegram 等 15+ 平台**

基于 OneBot12 标准接口的事件驱动异步机器人框架：适配器层将各平台原生协议转换为统一事件，业务代码一次编写即可运行在 QQ、Telegram、Kook、云湖、微信公众号、Matrix、邮件等 15+ 平台。提供插件热插拔、热重载、SendDSL 链式发送、多轮对话、三维 Scope 权限控制与事件覆盖机制，附带 Dashboard 管理面板、模块市场与 epsdk 脚手架 CLI。AI Builder 支持以自然语言生成可用模块。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 适配器层统一 OneBot12 事件模型，15+ 平台零改动复用业务代码
- 插件热插拔与保存即生效的热重载
- SendDSL 链式发送（@/回复/重试/超时/批量一行完成）与多轮对话系统
- AI Builder：自然语言描述需求直接生成可用模块

## 适用场景

- 为 QQ、Telegram、Kook 等多个平台同时部署同一套机器人业务逻辑
- 通过 Dashboard 管理面板可视化管理插件、日志与配置
- 用 Docker 快速部署机器人并持久化模块与配置
- 从模块市场安装社区功能模块即插即用

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L9: A modular, asynchronous bot framework based on the OneBot12 standard interface, event-driven. Business code is writt
> L56: Describe requirements in natural language, directly generate usable modules
> L239: The official and community-maintained module ecosystem includes the Dashboard management panel, MyServer AI-native

## 星数曲线

```mermaid
xychart-beta
    title "ErisPulse/ErisPulse 星数(近 8 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-23", "2026-12-04", "2026-12-06"]
    y-axis "stars" 57 --> 67
    line [58, 59, 58, 60, 64, 65, 66, 66]
```

2026-11-06 58 → 2026-12-06 66（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `a93c2c2a5129` · [字段定义](../../DATASET.md)*
