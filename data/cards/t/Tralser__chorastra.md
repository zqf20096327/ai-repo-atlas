# Tralser/chorastra

⭐ 7 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/Tralser/chorastra) · 个人维护

**统一调度已有 Claude/Codex/Gemini 订阅与本地模型的桌面应用和 CLI**

Chorastra 是桌面应用加 CLI，协调用户已有的付费 AI 订阅与本地模型：通过各厂商官方 CLI 客户端与用户自己的登录使用服务，无需 API key；跨厂商共享项目记忆（brief、决策、笔记）；发送前显示上下文分项 token 占用与费用估算，并读取各家剩余配额。提供 Chat/Council/Audit/Plan/Agent 五种工作模式，Agent 在隔离副本中改文件并自动跑测试。仅支持 Windows 和 Linux，需 Python 3.15+ 与 Git，标准库实现、无第三方依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 五种工作模式：Chat、Council（多模型独立作答）、Audit（一答一审）、Plan、Agent
- 跨厂商共享项目记忆，配额与重置时间集中显示
- 发送前 token 分项展示与费用估算，路由/记忆/差分由纯代码完成、零 token 开销
- Agent 在隔离副本工作，完成后自动运行项目测试，支持 undo

## 适用场景

- 把多个 AI 订阅当作一个团队在同一项目上协作
- 同一问题让多个模型独立作答后对比综合
- 在配额用尽前自动切换到备选模型继续工作
- 用本地 Ollama 模型零成本完成日常问答

## 场景标签

`编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L19: **Chorastra is a desktop app and CLI that coordinates the AI plans and local models you already have.** It sends
> L67: |**The plans you already pay for**|Chorastra works through the official command-line clients of Claude, Codex and A
> L110: Routing, memory selection, quota tracking and diffs are ordinary code. They spend no tokens. Models are called

## 星数曲线

```mermaid
xychart-beta
    title "Tralser/chorastra 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-25"]
    y-axis "stars" 6 --> 8
    line [7, 7]
```

2026-12-21 7 → 2026-12-25 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `51f0e809881a` · [字段定义](../../DATASET.md)*
