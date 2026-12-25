# ErisPulse/ErisPulse

⭐ 67 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/ErisPulse/ErisPulse) · [官网](https://www.erisdev.com) · 组织维护 · 中文 README

**多平台机器人框架：业务代码写一次适配 15+ 平台**

基于 OneBot12 标准接口的事件驱动异步机器人框架，Python 编写。通过适配器层把 QQ、Telegram、Kook、Yunhu、微信公众号等 15+ 平台的原生协议转为统一事件，业务模块不感知平台差异；提供插件热插拔与热重载、SendDSL 链式发送、多轮对话管理、三维 Scope 权限控制、事件覆写，以及 Dashboard 管理面板、模块市场与 epsdk 脚手架 CLI。AI 相关部分为自然语言生成模块的 AI Builder 及生态中的 QvQChat agent 模块。提供安装脚本、Docker 镜像（amd64/arm64）、pip 与 uv tool 安装方式。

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

- 适配器层统一 15+ 平台协议为 OneBot12 标准事件，业务代码零改动跨平台
- 插件热插拔与热重载，改动即时生效
- SendDSL 链式发送与多轮对话状态管理
- Scope 三维权限控制与事件覆写，配置层面修改模块行为

## 适用场景

- 用同一套代码同时接入 QQ、Telegram、Kook 等多个平台跑机器人
- 通过模块市场和热重载快速增删机器人功能
- 在 Dashboard 面板里集中管理插件、日志和配置
- 用 AI Builder 从自然语言需求生成可用模块

## 场景标签

`Agent 框架` `代码生成` · 领域:Agent 开发

## 证据(README 行号)

> L9: An event-driven, modular, asynchronous robot framework based on the OneBot12 standard interface. Business code is wr
> L52:  AI Assistance
> L298: |**Adapter**|Adapter management; BaseAdapter base class for unified event conversion and SendDSL sending, supporti

## 星数曲线

```mermaid
xychart-beta
    title "ErisPulse/ErisPulse 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-04", "2026-12-12", "2026-12-25"]
    y-axis "stars" 64 --> 68
    line [65, 66, 67, 67]
```

2026-11-26 65 → 2026-12-25 67（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `df8939c218a2` · [字段定义](../../DATASET.md)*
