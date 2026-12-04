# s-shemmee/remember-me

⭐ 3 · TypeScript · MIT · 推送 2026-11-25 · [GitHub](https://github.com/s-shemmee/remember-me) · [官网](https://rememberme.shemme.codes/) · 个人维护

**记录亲友生日与礼单的全栈 PWA，附 RAG 帮助助手**

面向个人用户的全栈 Web 应用：集中管理亲友生日与重要日期并提醒、创建心愿单并与好友连接、支持私密预留礼物（所有者不可见预留人），可作为 PWA 安装并使用离线外壳。技术栈为 Next.js App Router、TypeScript、Supabase（Postgres/Auth/Storage/Edge Functions），数据受 Row Level Security 保护。可选的 Noor 助手基于 RAG，从帮助内容、FAQ 与公开法律页面检索段落作答并附来源链接，默认关闭，需自行配置提供商凭证（仅服务端）。本地运行需 Node.js 22+、pnpm 与 Docker Desktop。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 生日/重要日期集中管理与提醒
- 心愿单私密礼物预留，所有者不可见预留者
- 可安装的 PWA，离线外壳仅缓存静态资源
- 可选 RAG 助手 Noor，回答附来源链接、默认关闭

## 适用场景

- 记录亲友生日并设置提醒
- 与朋友共享心愿单并私下预留礼物
- 通过 AI 助手查询应用帮助内容

## 场景标签

`聊天机器人` `RAG` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L3: Remember Me is a gentle web app for keeping track of the birthdays and special days of people you love, sharing wish
> L16: - Optionally ask Noor questions about Remember Me, with answers grounded in its help content.
> L113: Noor's optional help assistant uses **Retrieval-Augmented Generation (RAG)**. It retrieves passages from the help 

## 星数曲线

```mermaid
xychart-beta
    title "s-shemmee/remember-me 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-04"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-04 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `7c3794a07ca0` · [字段定义](../../DATASET.md)*
