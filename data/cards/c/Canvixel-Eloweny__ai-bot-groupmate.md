# Canvixel-Eloweny/ai-bot-groupmate

⭐ 104 · JavaScript · Apache-2.0 · 推送 2026-11-25 · [GitHub](https://github.com/Canvixel-Eloweny/ai-bot-groupmate) · [官网](https://github.com/Canvixel-Eloweny/ai-bot-groupmate) · 个人维护 · 中文 README

**把 QQ 小号接入 OpenAI 兼容模型，做群聊里的 AI 群友**

基于 OneBot v11 的 QQ 群机器人桥接软件，将备用 QQ 账号连接到任意 OpenAI 兼容模型，使 AI 以群成员身份参与对话：@响应、按概率插话、休息时段、记忆群友与梗。提供零构建的本地网页控制台管理启动停止、模型切换、人设、记忆、插件与日志。需备用 QQ 账号与 NapCat（默认协议端，不随包分发）或 QQ 官方机器人 API；源码运行需 Node.js ≥22.13，Windows 提供安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持本地模型或 DeepSeek / Zhipu / Qwen 等 OpenAI 兼容端点，可自定义端点并带降级链
- 群原生行为机制：@提及、别名、概率插话带冷却、睡眠时段、拟人化消息拆分
- 零构建浏览器控制台：启动停止、扫码登录、人设与记忆编辑、日志用量查看
- 默认白名单失败关闭，CQ 码被构造为消息段以防注入

## 适用场景

- 让备用 QQ 小号在群里像群友一样插话接梗
- 用本地模型搭建数据不出本机的群聊机器人
- 通过网页控制台可视化管理机器人运行与人设

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L49: Estrella Bot is an **OneBot v11 bridge** that plugs a spare QQ account into any OpenAI-compatible model, plus a **z
> L54: - **Bring your own brain** — a local model (MLX / QwenChat), DeepSeek, Zhipu GLM, Qwen, or any OpenAI-compatible en

## 星数曲线

```mermaid
xychart-beta
    title "Canvixel-Eloweny/ai-bot-groupmate 星数(近 9 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-15", "2026-11-25", "2026-11-28"]
    y-axis "stars" 93 --> 105
    line [95, 96, 94, 102, 104, 103, 102, 104, 104]
```

2026-10-26 95 → 2026-11-28 104（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `bfd19ea14401` · [字段定义](../../DATASET.md)*
