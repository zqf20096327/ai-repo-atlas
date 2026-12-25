# SagarBiswas-MultiHAT/PhishGuard-AI

⭐ 28 · Python · MIT · 推送 2026-11-12 · [GitHub](https://github.com/SagarBiswas-MultiHAT/PhishGuard-AI) · [官网](https://phishguard.multihat.dev) · 个人维护

**面向普通用户的 AI 生成钓鱼邮件识别训练网页游戏**

基于 Flask 的互动网页游戏：每轮由 LLM 实时生成一封仿真邮件，玩家在 10 秒内判断钓鱼或合法。采用双模型共识引擎——一个模型撰写邮件草稿，另一个独立模型在不知标签的情况下复核打分（1-5 分），双方一致且分数≥3 才采用，否则丢弃重生成。含 30+ 场景威胁分类目录、429 限流时的 60 秒熔断与 Groq 备用通道、后台预取下一题缓存、玩家反馈经 SMTP 邮件回传，并附 61 项通过的测试套件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双模型共识引擎：写作者生成、独立复核者打分，质量门限过滤
- OpenRouter 限流触发熔断并自动切换 Groq 备用通道
- 30+ 工作场所/消费场景的钓鱼情境目录（CEO 欺诈、MFA 疲劳等）
- 异步预取缓存实现下一题零延迟加载

## 适用场景

- 训练自己和团队识别钓鱼邮件的直觉
- 以游戏化方式开展网络安全科普教育
- 快速判断可疑邮件时进行限时实战演练

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L20: Welcome to **PhishGuard**! This is a fast-paced, interactive web game designed to help anyone train their instincts
> L34: * **Dual-AI Verification:** To make sure the game is always accurate, we use two separate AI models. One creates th
> L107: Instead of relying on a single AI, PhishGuard uses a **resilient hybrid Consensus Engine**:

## 星数曲线

```mermaid
xychart-beta
    title "SagarBiswas-MultiHAT/PhishGuard-AI 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-11-26 28 → 2026-12-25 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7bd33adb5b53` · [字段定义](../../DATASET.md)*
