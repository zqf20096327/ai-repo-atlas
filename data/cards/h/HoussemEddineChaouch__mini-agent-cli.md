# HoussemEddineChaouch/mini-agent-cli

⭐ 15 · HTML · MIT · 推送 2026-07-25 · [GitHub](https://github.com/HoussemEddineChaouch/mini-agent-cli) · [官网](https://mini-agent-cli.vercel.app) · 个人维护

**面向学习者的轻量 CLI AI 代理：读文件/写文件/跑命令**

基于 Node.js 的命令行 AI 代理，通过工具调用循环接入 Google Gemini（默认 gemini-2.5-flash）：提供交互式多轮聊天，模型可解析 JSON 工具调用来读取/写入/追加/删除文件、列目录、抓取 URL、执行 shell 命令，并将工具结果回传生成最终回答；显示工具选择理由与彩色输出、响应耗时，支持 --help 查看工具清单。README 说明其为理解 AI 代理原理的实践项目，需配置 GEMINI_API_KEY 方可运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 工具调用循环：JSON 工具检测、执行、结果回注上下文
- 7 种内置工具覆盖文件读写/列目录/抓取 URL/执行 shell 命令
- 多轮对话历史与工具选择理由的彩色展示
- --help 标志可在不启动代理时查看用法与工具

## 适用场景

- 在终端用自然语言让代理读写文件、执行命令
- 通过源码学习 AI 代理工具调用机制
- 抓取网页内容并转为纯文本供后续问答

## 场景标签

`AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L26: A lightweight CLI AI agent that can read files, write files, list directories and run commands — powered by Google 
> L33: - Tool-calling system (read, write, list files, run commands)

## 星数曲线

```mermaid
xychart-beta
    title "HoussemEddineChaouch/mini-agent-cli 星数(近 5 点)"
    x-axis ["2026-12-09", "2026-12-15", "2026-12-20", "2026-12-21", "2026-12-23"]
    y-axis "stars" 9 --> 16
    line [10, 13, 14, 15, 15]
```

2026-12-09 10 → 2026-12-23 15（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `d46e30b2bc8a` · [字段定义](../../DATASET.md)*
