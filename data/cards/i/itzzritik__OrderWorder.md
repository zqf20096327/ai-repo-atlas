# itzzritik/OrderWorder

⭐ 143 · Python · 推送 2026-09-29 · [GitHub](https://github.com/itzzritik/OrderWorder) · [官网](https://orderworder.ritik.me) · 个人维护

**AI 餐厅助手赋能的无接触扫码点餐全栈 Web 应用**

面向餐厅顾客与经营者的全栈点餐平台：顾客扫桌上二维码即可浏览菜单、加购下单，无需下载 App；内置名为 Jarvis 的 AI 助手，基于 Google Gemini（Gemma-27b）与 Vercel AI SDK，通过实时注入 MongoDB 菜单数据回答配料/过敏原问题并给出推荐，不使用向量数据库。后厨有实时订单看板，管理端可管理桌台、订单、库存与工资。技术栈为 Next.js + MongoDB + SCSS，部署在 Vercel，README 提供 Live Demo 与演示账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 二维码扫码点餐，顾客无需下载 App
- Jarvis AI 助手实时注入菜单数据做推荐与过敏原问答，无需向量数据库
- 后厨实时订单看板与管理面板（桌台/订单/库存/工资）
- Next.js + MongoDB + SCSS 全栈实现，NextAuth 认证

## 适用场景

- 开餐厅的商家搭建无接触扫码点餐系统
- 顾客扫码点餐并向 AI 助手咨询菜品与过敏原
- 后厨与管理端实时跟踪订单和库存

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L13: OrderWorder is a full-stack, AI-powered contactless dining platform designed to digitize restaurant operations. Fro
> L17: - 🤖 **AI-Powered Assistant**: Chat with Jarvis, your intelligent restaurant assistant for personalized menu recomme
> L25: Built on **Google Gemini (Gemma-27b)** via **Vercel AI SDK**, Jarvis uses advanced prompt engineering to act as a v

## 星数曲线

```mermaid
xychart-beta
    title "itzzritik/OrderWorder 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-21", "2026-12-28", "2027-01-02"]
    y-axis "stars" 140 --> 144
    line [142, 141, 142, 143, 143]
```

2026-12-04 142 → 2027-01-02 143（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-22 · 置信度 high · 依据 README sha `4cfad88fe0f2` · [字段定义](../../DATASET.md)*
