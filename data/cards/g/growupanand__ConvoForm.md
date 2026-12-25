# growupanand/ConvoForm

⭐ 102 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/growupanand/ConvoForm) · [官网](https://convoform.com) · 个人维护

**将传统表单转换为 AI 对话式数据收集体验的工具**

ConvoForm 是一个表单类 Web 应用，把静态表单转换为聊天式交互的收集流程：用户以对话形式回答问题，AI 在实时校验回答并按需追问；也支持用自然语言描述需求让 AI 生成表单结构。技术栈为 Next.js + tRPC + PostgreSQL + Drizzle ORM，认证使用 Better Auth/Clerk，实时编辑器提供即时预览，提交页可自定义品牌样式。支持自托管，需 Node.js 22+、Bun 与 PostgreSQL，可选 Docker；频道服务器支持 Telegram webhook。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言描述需求生成表单
- 聊天式对话界面收集数据，AI 实时校验并追问
- 实时编辑器即时预览表单变更
- 支持 Telegram webhook 的频道服务器

## 适用场景

- 把问卷表单改成对话式收集，提高填写完成度
- 让 AI 根据描述快速生成表单结构
- 自托管一个可自定义品牌的表单收集服务

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L12: ConvoForm transforms traditional, static forms into interactive, AI-powered conversational experiences. It makes da
> L17: - **Conversational Interface**: Users answer questions in a chat format rather than filling out input fields.
> L18: - **Smart Validation**: AI validates responses in real-time and asks follow-up questions if needed.

## 星数曲线

```mermaid
xychart-beta
    title "growupanand/ConvoForm 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 101 --> 103
    line [102, 102]
```

2026-11-26 102 → 2026-12-25 102（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `2e091396f7a3` · [字段定义](../../DATASET.md)*
