# priyamgupta281/mini_me

⭐ 9 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/priyamgupta281/mini_me) · 个人维护

**本地 AI agent，用你的口吻起草聊天回复**

在本地机器上运行的 agent：粘贴收到的消息后生成回复草稿，用户接受、编辑或拒绝后自行复制发送，产品本身从不发送消息。模型通过 Ollama 本地运行，默认禁止云端调用；对计划、金钱、人情类问题先询问用户再补全；从被接受的回复中学习写作风格；支持英文与罗马字印地语（Hinglish）；另含一个仅能写文本的本地 Assistant 标签页。安装需 uv、Ollama 0.11.10+、约 10 GB 磁盘与约 8 GB 内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 草稿式交互：生成、接受/编辑/拒绝，从不自动发送
- 仅允许本地 Ollama，除非显式设置 ALLOW_CLOUD=true
- 保存前隐藏电话号码、邮箱、链接、UPI ID 等个人信息
- 支持英文与罗马字印地语（Hinglish）混合消息

## 适用场景

- 帮我在聊天软件里快速起草像我自己写的回复
- 离线/隐私敏感环境下处理个人消息
- 让本地助手写、翻译、总结、解释或写代码

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7: A local agent that drafts chat replies in your voice. Paste a message, get a draft, then accept, edit or reject it.
> L16: - **It stays on your machine.** The models run locally through Ollama. There's no account and no cloud.

## 星数曲线

```mermaid
xychart-beta
    title "priyamgupta281/mini_me 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 8 --> 10
    line [9, 9]
```

2027-01-01 9 → 2027-01-02 9（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `b9e732f49038` · [字段定义](../../DATASET.md)*
