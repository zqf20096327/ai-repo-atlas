# aadilchallawala-cloud/diff-chat

⭐ 8 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/aadilchallawala-cloud/diff-chat) · [官网](https://pypi.org/project/diff-chat/) · 个人维护

**多模型同群聊客户端：一条提问同时得到多家模型回答**

本地运行的桌面/浏览器聊天应用：一次提问可让 Claude、ChatGPT、Gemini 与本地 Ollama 模型在同一会话中分别作答，复用用户已有的各订阅计划。支持 @ 指定回答者、多轮继续、求同轮次、合并答案、并排 Diff 对比、共享记忆笔记、文档与图片附件、聊天导出为 Markdown/JSON。机制上通过各官方 CLI 实现接入，在本地 127.0.0.1 启动服务并用 token 保护；聊天数据留在本机，无遥测。依赖各 CLI 版本与账号规则，非官方产品。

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

- 同一会话中 Claude、ChatGPT、Gemini 与本地模型分别作答并互读回复
- Diff 视图并排对比两份回答并生成异同摘要
- 通过各提供商官方 CLI 接入，复用已有订阅计划
- 本地优先：聊天与记忆存于本机，支持仅用 Ollama 保持全程本地

## 适用场景

- 让多个模型回答同一问题并对比分歧
- 多模型轮流讨论直至达成一致立场
- 用本地模型处理不想发送到云端的对话

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L17: Ask once. Hear from Claude, ChatGPT, Gemini and local models in the same chat — on the plans you already pay for.
> L77: `diff-chat` starts a server on `127.0.0.1`. The private link it opens contains a fresh token that protects the API 
> L79: For Claude, ChatGPT and Gemini, diff runs the provider's official CLI in an empty temporary folder with file and sh

## 星数曲线

```mermaid
xychart-beta
    title "aadilchallawala-cloud/diff-chat 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 3 --> 9
    line [4, 6, 7, 8, 8]
```

2026-12-03 4 → 2026-12-25 8（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `0e53ac90dc61` · [字段定义](../../DATASET.md)*
