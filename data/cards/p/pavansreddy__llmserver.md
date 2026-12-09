# pavansreddy/llmserver

⭐ 18 · Shell · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/pavansreddy/llmserver) · 个人维护

**给 Linux 用户的本地 LLM 一键运行与网关管理脚本**

llmserver 是单个 bash 脚本，在 Linux 上安装并运行 llama.cpp、vLLM 和 Ollama 三种推理引擎。启动模型前检查显存适配、选择 GPU 与端口、对照 Hugging Face 扫描与 SHA-256 校验文件；每个模型提供独立的 OpenAI 兼容端点，另有网关统一地址、可选 Open WebUI 团队聊天（含文档检索）、SearXNG 私有网页搜索与沙箱内模型终端。设计上不依赖 Docker、sudo 或系统 Python，全部文件置于 ~/.llmserver。需要 Linux x86-64/ARM64、bash 4.4+ 及 glibc 2.35+；GPU 为可选。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单脚本安装并管理 llama.cpp、vLLM、Ollama 三种引擎
- 模型启动前执行显存适配检查与 SHA-256/HF 扫描安全校验
- OpenAI 兼容端点加统一网关，支持按请求自动启停模型
- 可选 Open WebUI 团队聊天、SearXNG 私有搜索与沙箱终端

## 适用场景

- 在内网 Linux 服务器上给团队提供本地模型 API
- 用 Open WebUI 与文档检索搭建私有聊天服务
- 按显存容量规划并启动多个本地模型
- 校验模型文件安全性后沙箱运行

## 场景标签

`推理引擎` `RAG` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7: llmserver is a single bash script. It installs and runs **llama.cpp**, **vLLM** and **Ollama** for you. Before a mod
> L22: - **One script.** No Docker, no sudo, no system packages, no system Python.
> L88: Any OpenAI-compatible client works with `http://HOST:PORT/v1`.

## 星数曲线

```mermaid
xychart-beta
    title "pavansreddy/llmserver 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-09"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-03 18 → 2026-12-09 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `3549fb71887e` · [字段定义](../../DATASET.md)*
