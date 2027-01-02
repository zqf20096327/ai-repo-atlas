# lacymorrow/paperclip-plugin-agent-usage

⭐ 15 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/lacymorrow/paperclip-plugin-agent-usage) · [官网](https://www.npmjs.com/package/paperclip-plugin-agent-usage) · 个人维护

**Paperclip 插件：追踪 AI 提供商用量配额并暴露给 agent**

面向 Paperclip 平台的插件，追踪 AI 提供商的用量配额，在仪表盘以色条展示会话/每周/按模型的用量，提供详细用量页与按 agent 的 token 消耗排名。向 agent 暴露 get-usage 等工具供其在发起开销前查询剩余容量。每 15 分钟轮询，自动从 ~/.claude 或 macOS Keychain 检测 OAuth 令牌，API 失败时可回退到 CLI 读取。通过 Paperclip 插件管理器或 REST API 安装，以 npm 包分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 仪表盘用量条形图与详细用量页、配额重置时间
- get-usage / get-usage-summary / get-agent-usage 三个 agent 工具
- 按 agent 的 token 用量排名，读取宿主 core 表但不自存数据
- OAuth 令牌自动检测（~/.claude、Keychain、密钥引用）与 CLI 回退

## 适用场景

- agent 在执行昂贵调用前自查剩余配额
- 管理多个 agent 时查看谁消耗了订阅额度
- 在仪表盘上监控配额窗口重置时间

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L17: A Paperclip plugin that tracks AI provider usage quotas and exposes real-time data to your agents and the dashboard
> L191: - Paperclip — the AI agent platform this plugin extends.

## 星数曲线

```mermaid
xychart-beta
    title "lacymorrow/paperclip-plugin-agent-usage 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-16", "2027-01-02"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-04 14 → 2027-01-02 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `3fe56ba2e99b` · [字段定义](../../DATASET.md)*
