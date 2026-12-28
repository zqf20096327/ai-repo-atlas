# wilfison/ai-usagebar

⭐ 24 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/wilfison/ai-usagebar) · 个人维护 · 中文 README

**GNOME 顶栏扩展：显示各家 AI 套餐用量余量**

GNOME Shell 47-51 扩展，在顶栏以标签（如 `42% · 3h12m`）显示各 AI 提供商的套餐用量，颜色随接近限额变化；点击弹出详情面板，含桌面小组件、多提供商并排固定、限额前通知、预付余额转进度条等功能。Claude/Codex 无需配置即可读取已保存的登录凭据，其余提供商填 API key；密钥存入 GNOME Keyring，声明无遥测，刷新最短间隔 5 分钟。支持 9 种语言界面。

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

- 顶栏标签与弹出面板展示 11 类提供商的会话/周/月用量与余额
- Claude 与 Codex 读取本机已有登录凭据，无需设置
- 密钥存入 GNOME Keyring，声明无遥测与追踪
- 自定义 JSON 端点可作为提供商接入

## 适用场景

- 订阅了 Claude/Codex 等套餐，想在顶栏随时查看用量余量
- 同时使用多个 AI API，统一监控余额与限额
- 在周配额快被浪费前收到提醒

## 场景标签

 · 领域:桌面工具/AI 用量监控

## 证据(README 行号)

> L3: # AI Usage Bar
> L8: GNOME Shell 47 to 51
> L41: |**Anthropic (Claude)**|Session and weekly usage, model limits, extra usage, credits, plan|Be logged in to Claude C

## 星数曲线

```mermaid
xychart-beta
    title "wilfison/ai-usagebar 星数(近 7 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-09", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-28"]
    y-axis "stars" 18 --> 25
    line [19, 20, 21, 22, 23, 24, 24]
```

2026-11-29 19 → 2026-12-28 24（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a1296ca92824` · [字段定义](../../DATASET.md)*
