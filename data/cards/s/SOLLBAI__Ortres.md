# SOLLBAI/Ortres

⭐ 4 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/SOLLBAI/Ortres) · [官网](https://ortres-web.vercel.app/) · 个人维护 · 中文 README

**给团队统一管理多个 AI 编码 harness 的编排工作台**

将 Codex、Claude Code、Cursor、OpenCode、Pi 等多个 AI 编码 harness 收进单一工作区，支持把多个 agent 组成带 manager 的团队分工协作。核心机制：自动发现本机的本地模型服务器（Ollama、LM Studio、llama.cpp、vLLM 等）并接入 agent，经内置推理网关做按服务器排队、失控回复中断与用量统计；默认优先本地模型，删除全部遥测。桌面端打包服务器，浏览器与移动端可访问同一工作区。是 T3 Code 的 fork，Windows 提供安装包，Linux 需从源码构建。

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

- 多 harness 统一工作区：Codex、Claude Code、Cursor、Grok、OpenCode、Pi 等并排接入
- 团队协作：manager 拆分请求、分发任务、按需向用户请求决策
- 自动发现本机 Ollama/LM Studio/llama.cpp/vLLM/SGLang/TensorFold 并一步接入
- 推理网关：按服务器排队、失控回复看门狗、token 用量与时延统计

## 适用场景

- 团队把多个编码 agent 放进一个带 manager 的群里协作干活
- 在自有硬件上跑本地模型并让代码不经过云端
- 通过 SSH 把项目加到远程机器并远程管理 agent 会话

## 场景标签

`编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A multi-harness orchestration platform that unifies multiple AI coding harnesses into a single workspace to manage
> L37:  Ortres finds Ollama, LM Studio, llama.cpp, vLLM, SGLang and TensorFold on your machine and links an agent in one s
> L145: Linked providers send their requests through Ortres, which:

## 星数曲线

```mermaid
xychart-beta
    title "SOLLBAI/Ortres 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-28", "2026-12-30"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-18 3 → 2026-12-30 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `c249bda77ab0` · [字段定义](../../DATASET.md)*
