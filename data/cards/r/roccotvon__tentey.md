# roccotvon/tentey

⭐ 3 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/roccotvon/tentey) · [官网](https://tentey.com) · 个人维护

**开源 iPhone 会议中心：口袋录音、生成待办、一键跟进**

面向 iPhone 用户的会议记录与协作应用：手机锁屏后台录音并按日历标注发言人，会议结束后生成行动项，从笔记撰写跟进邮件并经用户自己的 Gmail/Outlook 只发不读地发出，附带下次会议日历邀请。围绕笔记提供团队聊天，@tentey/@recap/@draft 三类 AI Agent 基于团队笔记回答与起草。技术栈为 Expo SDK 58 + React Native 客户端、Vercel Functions 服务端（Anthropic Claude 处理笔记与 Agent，xAI 做语音转写）、Supabase Postgres 数据库，支持自托管，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 锁屏后台录音，按日历匹配真实发言人姓名
- 行动项生成与一键发送跟进邮件（仅发送权限，不读收件箱）
- @tentey/@recap/@draft 三类 Agent 基于团队笔记作答并引用出处
- MCP 服务器提供只读笔记搜索，供 Claude 等 MCP 客户端接入

## 适用场景

- 开会时用手机录音，会后自动拿到待办与跟进邮件
- 团队围绕会议笔记讨论并让 AI Agent 代答代写
- 接入 MCP 客户端搜索自己的会议笔记与行动项
- 自托管整套会议记录服务以保证数据自主

## 场景标签

`知识库管理` `语音识别` · 领域:知识与检索

## 证据(README 行号)

> L35: |**Agents in the chat**|`@tentey` answers from the team's notes, `@recap` catches everyone up, `@draft` writes the 
> L54: |Server (`server/`)|Vercel Functions (Node), Anthropic Claude for notes, answers and agents, xAI for speech-to-text

## 星数曲线

```mermaid
xychart-beta
    title "roccotvon/tentey 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-23"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-19 3 → 2026-12-23 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `5c9d77a19b8d` · [字段定义](../../DATASET.md)*
