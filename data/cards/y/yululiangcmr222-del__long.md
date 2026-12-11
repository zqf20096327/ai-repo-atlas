# yululiangcmr222-del/long

⭐ 7 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/yululiangcmr222-del/long) · [官网](https://yululiangcmr222-del.github.io/long/) · 个人维护 · 中文 README

**本地优先的编程 agent，接 OpenAI 兼容模型做文件编辑与 Bash 执行**

Long 是一个运行在用户本机的 TypeScript 编码 agent，提供终端 CLI、本地 Web UI 与 Electron 桌面端三种入口。它连接任意支持工具调用的 OpenAI Chat Completions 兼容模型，实时展示文件读写、编辑与 Bash 命令执行过程；会话保存在本地存储，可在项目间恢复，并在上下文紧张时对旧消息做摘要。默认工具集为 read/write/edit/bash，支持 AGENTS.md 项目指令、运行中追加指令与合作式取消。仅面向单用户与可信项目，工具执行无逐次审批，不应暴露为公网端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI、Web UI 与 Electron 桌面端三种使用方式
- 连接任意支持工具调用的 OpenAI Chat Completions 兼容模型
- 会话本地存储，可跨项目恢复与归档
- 工具运行过程实时可见，Bash 输出有界预览并落盘日志

## 适用场景

- 在本地项目里让模型执行读写文件与运行命令的编码任务
- 通过 CLI 脚本化发起一次性编码问答
- 在断开浏览器后重连查看仍在运行的任务进度

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: Long is a TypeScript coding agent that runs on your machine. Open a project in the web or desktop client, connect a
> L16: - **Bring your own model:** connect a tool-capable OpenAI Chat Completions-compatible provider.
> L34: Long supports the **OpenAI Chat Completions** protocol. Choose a model that supports tool calls; a successful model

## 星数曲线

```mermaid
xychart-beta
    title "yululiangcmr222-del/long 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-11"]
    y-axis "stars" 6 --> 8
    line [7, 7]
```

2026-12-03 7 → 2026-12-11 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `91a1a093874f` · [字段定义](../../DATASET.md)*
