# wilfison/ai-usagebar

⭐ 24 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/wilfison/ai-usagebar) · 个人维护

**GNOME 顶栏扩展：显示 Claude/Codex 等 AI 套餐用量余量**

面向使用多家 AI 订阅计划的 GNOME 桌面用户，在顶栏显示用量百分比与剩余时间，随接近限额变色并在临额前通知；支持会话/周配额、预付余额转为进度条、多供应商并排固定、Claude Code 会话上下文窗口监控。凭据通过本地已登录会话或 API key 读取，密钥存入 GNOME Keyring，无遥测。需 GNOME Shell 47-51，从 GitHub Releases 安装 zip 包，无构建步骤。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 顶栏标签显示用量百分比与剩余时间，按阈值变绿/橙/红
- 支持 Anthropic、OpenAI、Z.AI/GLM、DeepSeek、Kimi 等 11 类供应商与自定义 JSON 端点
- 读取 Claude Code/Codex CLI 已保存的登录，无需额外配置
- 密钥存入 GNOME Keyring，无遥测，仅向对应供应商发送请求

## 适用场景

- 在 GNOME 桌面监控 Claude/Codex 订阅配额的消耗进度
- 同时固定多个 AI 供应商用量并排查看
- 在周配额重置前收到提醒避免额度浪费
- 查看 Claude Code 各会话上下文窗口占用

## 场景标签

 · 领域:开发者工具/桌面监控

## 证据(README 行号)

> L5: **See how much of your AI plan you have left, right in the GNOME top bar.**
> L53: Claude and Codex need no setup: the extension reads the login those tools already saved. Kimi can use the Kimi Code
> L40: |**Anthropic (Claude)**|Session and weekly usage, model limits, extra usage, credits, plan|Be logged in to Claude C

## 星数曲线

```mermaid
xychart-beta
    title "wilfison/ai-usagebar 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-11-30", "2026-12-09", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 18 --> 25
    line [19, 20, 21, 22, 23, 24, 24]
```

2026-11-25 19 → 2026-12-24 24（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `0633700efa9a` · [字段定义](../../DATASET.md)*
