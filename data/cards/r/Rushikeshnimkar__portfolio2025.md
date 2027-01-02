# Rushikeshnimkar/portfolio2025

⭐ 23 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Rushikeshnimkar/portfolio2025) · [官网](https://www.rushikeshnimkar.com/) · 个人维护

**AI 版本人格聊天与主题生成的个人作品集网站**

基于 Next.js 与 TypeScript 的个人作品集网站，部署于 rushikeshnimkar.xyz。包含动画 Clippy 助手与 AI 聊天：访客可与作者 AI 化身对话，基于 Pinecone 向量检索个人信息；通过 Clippy 输入可请求模型生成页面主题（配色、排版、区块顺序），生成的 CSS 属性经验证后应用，脚本与 HTML 不被执行。支持邮件起草（Gmail SMTP 发送）、暗色模式、响应式设计。同步脚本需 Pinecone/Google 凭据，缺省时跳过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 化身聊天：第一人称 persona 配 Pinecone 检索个人信息
- 通过 Clippy 输入由模型生成页面主题（配色/排版/区块顺序），CSS 属性经验证后应用
- AI 邮件起草，经 Gmail SMTP 发送
- 带备份与验证的 Pinecone 命名空间同步脚本

## 适用场景

- 访客与我的 AI 化身聊天了解我的项目
- 让我网站的主题由 AI 按访客请求动态生成
- 用向量检索管理个人资料的问答

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: Next.js portfolio with an animated Clippy assistant, AI chat, and customizable themes.
> L42: - `lib/chat/`: first-person persona, Pinecone retrieval, intent matching and structured cards.
> L48: Requests through the existing Clippy input retrieve page structure from Pinecone and include current rendered selec

## 星数曲线

```mermaid
xychart-beta
    title "Rushikeshnimkar/portfolio2025 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-12-03 23 → 2027-01-02 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `e52e803da660` · [字段定义](../../DATASET.md)*
