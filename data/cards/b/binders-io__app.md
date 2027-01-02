# binders-io/app

⭐ 26 · Swift · GPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/binders-io/app) · [官网](https://binders.io) · 组织维护

**macOS 本地优先的听写、会议记录与知识记忆应用**

一款开源 GPL v3 的 Mac 应用，将语音、会议与写入内容转为笔记、待办与可提问的记忆库；语音经 Parakeet/Whisper 在 Neural Engine 上本地转录，文本处理默认走本机 Ollama，亦可用内置 MLX 模型。功能含全局面听写、会议纪要与待办提取、写作捕获、知识图谱检索、看板，并通过 MCP 服务器让 Claude Code 等外部 AI 工具访问其知识库与看板。无账号、无自建云，数据存本地文件，团队共享走用户自己的同步盘。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按住 fn 全局听写，文本清理后落入任意应用光标处
- 会议录音生成摘要、决策与按人归口的行动项
- 本地知识图谱：按语义搜索并以来源作答
- 内置 MCP 服务器供 Claude Code 等工具检索知识库与操作看板

## 适用场景

- 会议中记录并自动提炼每人承诺的待办
- 全日语料本地留存，按语义提问自己的工作记录
- 让外部 AI agent 通过 MCP 检索我的笔记与任务看板
- 无云端依赖的隐私听写替代方案

## 场景标签

`知识库管理` `知识图谱` `语义搜索` `语音识别` · 领域:知识与检索

## 证据(README 行号)

> L5: Binders is a free Mac app that turns what you say, what you hear in meetings and what you write into notes, to-dos a
> L77: - Speech is transcribed on the Neural Engine with Parakeet or Whisper. Audio is never uploaded.
> L78: - Formatting, notes, answers and to-do detection use a language model in Ollama on your Mac by default,

## 星数曲线

```mermaid
xychart-beta
    title "binders-io/app 星数(近 3 点)"
    x-axis ["2026-12-03", "2027-01-01", "2027-01-02"]
    y-axis "stars" 24 --> 27
    line [25, 26, 26]
```

2026-12-03 25 → 2027-01-02 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `5658ce2537ac` · [字段定义](../../DATASET.md)*
