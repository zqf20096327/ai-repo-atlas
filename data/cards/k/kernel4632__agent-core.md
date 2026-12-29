# kernel4632/agent-core

⭐ 16 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/kernel4632/agent-core) · 个人维护 · 中文 README

**嵌入项目的轻量 TypeScript Agent 循环核心库**

一个 TypeScript 编写的 AI Agent 核心包：给定模型和一组工具对象后，自动执行「问模型→执行工具→再问模型」的循环直至任务完成。工具可在内存中定义，或经 Agent.Tool.load 从文件读取并在子进程运行（超时/取消时 SIGKILL）。支持 chat/responses/anthropic/gemini 四种协议、上下文自动压缩、指数退避重试、tool-approve 事件拦截，以及用文字协议模拟工具调用。核心不带 MCP 连接，由宿主包装后注入。需 Node.js ≥ 20。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动运行工具调用循环，stop() 立即生效且文件工具以子进程运行
- 支持 chat/responses/anthropic/gemini 四种协议与流式输出
- 上下文自动压缩（阈值/溢出触发）与指数退避重试
- textTools 文字协议模拟工具调用，兼容不支持原生工具调用的模型

## 适用场景

- 在自己的 Node.js 应用中嵌入 Agent 工具循环能力
- 把 MCP 服务器的工具包装后接入自有 Agent 流程
- 给不支持原生工具调用的模型接入工具调用能力

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L6: 一个轻量的 AI Agent 核心包（TypeScript）。给它一个模型和一组工具对象，
> L20: 模型每次回复要么"调用某个工具"，要么"我做完了"。这个包负责把循环跑起来；你只需要写工具，把工具对象交给它。
> L176: 配置写在顶层，另带 `id`、`history`、`tools`（工具对象数组）、`contextRatio`、`ratios`。同步返回实例，没有任何 I/O。

## 星数曲线

```mermaid
xychart-beta
    title "kernel4632/agent-core 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-04", "2026-12-29"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-11-30 15 → 2026-12-29 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `110525aaaf72` · [字段定义](../../DATASET.md)*
