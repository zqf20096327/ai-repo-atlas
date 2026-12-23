# ellivien/ellivien-pulsetap

⭐ 20 · JavaScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/ellivien/ellivien-pulsetap) · 个人维护

**AI 伴侣主动发起 Web Push 通知的参考实现**

一个自支持的参考实现：在 AI 伴侣门户关闭期间，由伴侣模型在计划触发的机会点自主判断是否有理由发起私密 Web Push 通知，静默是合法决策。包含 Netlify Functions（配置、上下文、订阅、状态、收件箱、定时决策）、Netlify Blobs 持久化、基于 VAPID 的标准 Web Push、service worker 处理器与浏览器集成示例；通过免打扰时段、每日上限、最小间隔与近期会话暂停约束每次调用。定位为参考集成而非托管服务，不提供个人安装与技术支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 伴侣模型自主决定是否推送，静默为合法决策
- 免打扰时段/每日上限/最小间隔/近期会话暂停四重约束
- 基于 VAPID 的标准 Web Push 与 service worker 处理器
- 决策状态与收件箱全程可检视，通知先存收件箱再投递

## 适用场景

- 为个人 AI 伴侣门户添加主动式通知能力
- 需要用户可控、可审计的主动触达机制时参考实现
- 在 Netlify 上搭建含定时函数与持久化的推送后端

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: PulseTap is an opt-in reference implementation that lets a personal AI
> L9: It is deliberately not a reminder scheduler. A scheduled opportunity asks the
> L28: The supplied scheduled function uses an OpenAI-compatible Chat Completions

## 星数曲线

```mermaid
xychart-beta
    title "ellivien/ellivien-pulsetap 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-22", "2026-12-23"]
    y-axis "stars" 17 --> 21
    line [18, 19, 20, 20]
```

2026-12-10 18 → 2026-12-23 20（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `3e74c232c9c1` · [字段定义](../../DATASET.md)*
