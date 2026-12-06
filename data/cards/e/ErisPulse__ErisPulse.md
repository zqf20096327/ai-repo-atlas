# ErisPulse/ErisPulse

⭐ 66 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/ErisPulse/ErisPulse) · [官网](https://www.erisdev.com) · 组织维护 · 中文 README

**多平台机器人框架：一次编写接入 15+ 平台**

基于 OneBot12 标准接口与事件驱动架构的模块化异步机器人框架：适配器层将各平台原生协议转换为统一事件，业务代码无需改动即可运行于 QQ、Telegram、Kook、云湖、微信公众号、邮件等 15+ 平台。提供事件总线与中间件链、五种事件处理器、插件热插拔与热重载、链式发送 DSL、多轮对话管理、三维权限 Scope、TOML 配置、SQLite 存储，并附带 Dashboard 管理面板、模块市场与 epsdk 命令行脚手架。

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

- 基于 OneBot12 统一事件模型，一次编写接入 15+ 平台
- 插件热插拔与保存即生效的热重载
- 链式发送 SendDSL：@、回复、重试、超时、批量一行完成
- Dashboard 管理面板与模块市场、epsdk 脚手架

## 适用场景

- 用同一套代码为 QQ、Telegram、Discord 等平台部署机器人
- 通过模块市场和热重载快速迭代机器人插件
- 用多轮对话模块收集信息并校验输入
- 用 Docker 一键部署带 Dashboard 的机器人实例

## 场景标签

 · 领域:聊天机器人/开发框架

## 证据(README 行号)

> L9: A modular, asynchronous robot framework based on the OneBot12 standard interface and event-driven architecture. Busi
> L76: - The **Event Bus** executes middleware chains first, then distributes events to five types of handlers based on ev
> L337: ## Ecosystem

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
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `61e57e0d2b20` · [字段定义](../../DATASET.md)*
