# optimalone/build-your-own-coding-agent

⭐ 107 · Python · MIT · 推送 2026-11-05 · [GitHub](https://github.com/optimalone/build-your-own-coding-agent) · [官网](https://buildyourowncodingagent.com) · 个人维护

**书籍配套代码库：教你用纯 Python 从零构建终端编码 agent**

《Build Your Own Coding Agent》一书的配套源码，按 12 章 + 附录提供每章结尾的可运行快照，最终得到约 800 行的终端 AI 编码 agent Nanocode，具备文件读写、shell 命令执行、代码搜索、跨会话记忆、网络搜索等能力。不依赖 LangChain、向量库或编排框架，仅用 requests 与 subprocess。README 声明其为教学基础，而非文件系统或 shell 沙箱；Ollama 本地模型要求 /api/ps 能报告上下文窗口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按章节组织的 12 个可运行快照，最终约 800 行 Python
- 仅依赖 requests 与 subprocess，不用框架与向量库
- 支持 Claude、DeepSeek 与 Ollama 本地模型
- 552 个离线快照测试，在 Python 3.12 与 3.15 验证

## 适用场景

- 跟着书的章节逐步学习 agent 的构建原理
- 以最小依赖的实现为基础扩展自己的编码 agent
- 参考 plan mode 与持久记忆等机制的示例实现

## 场景标签

`教程课程` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: This is the companion code repository for **Build Your Own Coding Agent** — a book that teaches you how to build an 
> L22: Each `chXX/` folder contains a complete, runnable snapshot of the code at the end of that chapter:
> L9: **Nanocode** is a terminal-based AI coding agent that can:

## 星数曲线

```mermaid
xychart-beta
    title "optimalone/build-your-own-coding-agent 星数(近 4 点)"
    x-axis ["2026-11-13", "2026-11-21", "2026-12-10", "2026-12-12"]
    y-axis "stars" 104 --> 108
    line [105, 106, 107, 107]
```

2026-11-13 105 → 2026-12-12 107（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `7fb9af741ee3` · [字段定义](../../DATASET.md)*
