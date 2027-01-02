# zaber-dev/phpllm

⭐ 28 · PHP · MIT · 推送 2026-12-27 · [GitHub](https://github.com/zaber-dev/phpllm) · [官网](https://phpllm.zaber.dev) · 组织维护

**在 PHP 应用内运行开源 LLM 的推理库，支持共享主机**

PHP-LLM 是一个 Composer 包，用于在 PHP 应用内直接运行 Qwen、Llama、Gemma 等 GGUF 开源模型，无需 Python、Docker 或 API key。关键机制：安装并托管 llama.cpp 作为推理引擎，按需拉取模型，进程跨请求共享；支持流式输出、JSON 结构化输出（映射到 PHP 类）、函数调用工具、嵌入向量，并提供与 Ollama/OpenAI 客户端兼容的 HTTP API 供其他语言调用。兼容 Laravel、Symfony、WordPress，可在共享主机与 CloudLinux 上运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任意 GGUF 模型可加载：ollama.com、Hugging Face、URL 或本地文件
- llama.cpp 引擎由包自动安装、启动、跨请求共享与闲置停止
- 提供与 Ollama 和 OpenAI 客户端兼容的 HTTP API
- 纯 PHP 备用引擎可在任何 PHP 环境运行小型模型

## 适用场景

- 在 PHP 项目里本地运行聊天、流式生成与嵌入
- 给已有 PHP API 加上函数调用工具的模型交互
- 在无 Docker/root 权限的共享主机上跑本地 LLM
- 让非 PHP 语言通过兼容 HTTP 端点访问本地模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L19: PHP-LLM runs open AI models such as Qwen, Llama and Gemma inside your PHP application. The model works on your own 
> L82: - **Fast.** The work is done by llama.cpp, which PHP-LLM installs, starts, shares between requests and stops when i
> L124: |HTTP API|Ollama and OpenAI compatible endpoints|

## 星数曲线

```mermaid
xychart-beta
    title "zaber-dev/phpllm 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 25 --> 29
    line [26, 27, 28, 28]
```

2026-12-30 26 → 2027-01-02 28（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `e743f6762fb9` · [字段定义](../../DATASET.md)*
