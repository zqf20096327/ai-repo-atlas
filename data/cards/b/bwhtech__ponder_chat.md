# bwhtech/ponder_chat

⭐ 3 · TypeScript · 推送 2026-12-08 · [GitHub](https://github.com/bwhtech/ponder_chat) · 个人维护

**给小团体的私有 AI 聊天应用，用一把 OpenRouter Key 运行**

面向小型团队/群组的邀请制聊天应用：管理员通过邮件邀请成员，成员以码或链接登录。每次模型调用请求 Zero Data Retention 端点，断线或刷新后回复可续写完成。功能包括带来源引用的网络搜索回答、引用回复片段追问、生成文档/幻灯片/网页 artifact、在无网络沙箱中对上传的 CSV/Excel 运行 Python、连接远程 MCP 服务器工具、工作区知识源（PDF/文本/Markdown/CSV/JSON 索引检索）、Skills 指令集、团队与每日额度管理、可见的记忆管理。模型来自 OpenRouter，每条回复标注所用模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每次调用请求 Zero Data Retention 端点，模型供应商不留存内容
- 回答中每个事实链接到来源页面，展示搜索与阅读步骤
- 沙箱内对附件运行 Python（pandas/matplotlib）生成图表与 CSV
- 支持远程 MCP 服务器连接器，改写类工具需逐次确认

## 适用场景

- 给小团队部署一个成员各有每日额度的私有聊天入口
- 把组织手册/年报等资料建为工作区，问答带出处引用
- 上传表格数据用自然语言提问并生成图表
- 通过 MCP 连接 Linear/Notion 等工具由对话操作

## 场景标签

`聊天机器人` `文档问答` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3:  A private chat app for a small group of people. It runs on the models of OpenRouter, and each person gets a daily c
> L123: Each new chat starts on Auto: for each message, OpenRouter's Auto Router picks one of Ponder's models and a reason
> L13: Ponder is invite-only. An admin invites people by email, and each person signs in with a code or a link. Every call

## 星数曲线

```mermaid
xychart-beta
    title "bwhtech/ponder_chat 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-09"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-05 3 → 2026-12-09 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `a1b66bba9e43` · [字段定义](../../DATASET.md)*
