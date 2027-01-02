# ellivien/ellivien-pulsetap

⭐ 21 · JavaScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/ellivien/ellivien-pulsetap) · 个人维护

**AI 伴侣主动推送通知的参考实现：由模型决定是否联系用户**

面向已有个人 AI 伴侣门户（portal）的可选通知组件参考实现：定时机会触发时，通过 OpenAI 兼容的 Chat Completions 调用让伴侣模型自行判断是否有恰当理由发起 Web Push 通知，沉默也是合法决策。内置免打扰时段、每日上限、最小间隔、近期对话暂停等约束；决策状态与收件箱对用户可见可审计。基于 Netlify Functions 与 Netlify Blobs，非即插即用托管服务，部署者需自行适配认证、托管与推送配置，官方不提供个人安装支持。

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

- 伴侣模型在每次定时机会自主决定是否推送，沉默为有效决策
- 免打扰时段（半小时边界）、每日上限、最小间隔、近期对话暂停四重约束
- 基于 VAPID 的标准 Web Push，决策与收件箱全程可见可审计
- Netlify Functions + Netlify Blobs 实现，含浏览器与 service-worker 集成示例

## 适用场景

- 为个人 AI 伴侣门户添加由模型自主决策的主动通知能力
- 在关闭门户页面时保持与 AI 伴侣的低打扰联系
- 以隐私优先方式搭建可审计的主动式 AI 交互原型

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: PulseTap is an opt-in reference implementation that lets a personal AI
> L9: It is deliberately not a reminder scheduler. A scheduled opportunity asks the
> L28: The supplied scheduled function uses an OpenAI-compatible Chat Completions

## 星数曲线

```mermaid
xychart-beta
    title "ellivien/ellivien-pulsetap 星数(近 5 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-22", "2026-12-31", "2027-01-02"]
    y-axis "stars" 17 --> 22
    line [18, 19, 20, 21, 21]
```

2026-12-10 18 → 2027-01-02 21（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `c640e949bb83` · [字段定义](../../DATASET.md)*
