# wilfison/ai-usagebar

⭐ 24 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/wilfison/ai-usagebar) · 个人维护

**在 GNOME 顶栏显示各家 AI 订阅额度用量的扩展**

面向 GNOME Shell（47-51）的扩展，在顶栏以标签形式显示 Anthropic、OpenAI、GLM、DeepSeek、Kimi、Ollama Cloud、MiniMax、Mistral、Grok、OpenRouter 等服务的套餐用量与余额，按阈值变色、临近限额时通知，支持桌面挂件、余额折算进度条与自定义 JSON 端点。无需伴随应用，凭已有登录或 API key 直接向各服务商查询；密钥存入 GNOME Keyring，无遥测。安装为 GitHub 发布的 zip，通过 gnome-extensions 加载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 顶栏标签显示用量百分比与重置倒计时，按 50%/75%/90% 阈值变色
- 支持 11 家服务商与自定义 JSON 端点，可多服务商并列显示
- Claude/Codex 无需配置，直接读取本机已有登录凭证
- 密钥存入 GNOME Keyring，密钥仅发往所属服务商，无遥测

## 适用场景

- 随时查看 Claude Code、Codex 等订阅额度的剩余量与重置时间
- 临近限额前收到通知，避免会话中断
- 同时监控多个 API 账户的余额与用量

## 场景标签

 · 领域:桌面工具/AI 服务用量监控

## 证据(README 行号)

> L5: **See how much of your AI plan you have left, right in the GNOME top bar.**
> L15: - 📊 Shows your usage as a small label in the top bar, like `42% · 3h12m`.
> L46: ## 🤖 Supported providers

## 星数曲线

```mermaid
xychart-beta
    title "wilfison/ai-usagebar 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-18", "2026-12-22", "2026-12-23", "2027-01-02"]
    y-axis "stars" 19 --> 25
    line [20, 21, 22, 23, 24, 24]
```

2026-12-04 20 → 2027-01-02 24（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `d4aa6eea73dc` · [字段定义](../../DATASET.md)*
