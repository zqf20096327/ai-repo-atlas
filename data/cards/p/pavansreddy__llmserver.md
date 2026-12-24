# pavansreddy/llmserver

⭐ 18 · Shell · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/pavansreddy/llmserver) · 个人维护

**单脚本在 Linux 上一键安装与运行本地 LLM 并提供网关与团队聊天**

llmserver 是一个 bash 脚本，为用户安装并管理 llama.cpp、vLLM、Ollama 三个推理引擎：启动前检查模型是否适配 GPU、自动选 GPU 与端口、对模型文件做 SHA-256 校验与安全扫描，引擎在 bubblewrap 沙箱中运行。每个模型暴露 OpenAI 兼容端点，网关把所有模型聚合到一个地址，支持按需加载与空闲停止；可选装 Open WebUI 团队聊天（含文档检索）、模型终端与 SearXNG 私有搜索。自装 Python，不用 Docker 与 sudo，全部内容位于 ~/.llmserver。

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

- 单脚本安装并管理 llama.cpp、vLLM、Ollama，自动规划 GPU 内存与端口
- 模型启动前做 SHA-256 校验、Hugging Face 扫描核对与 YARA 规则检查
- 网关聚合全部模型为 OpenAI 兼容端点，支持按需启动与空闲自动停止
- 可选 Open WebUI 团队聊天、模型沙箱终端与 SearXNG 私有搜索

## 适用场景

- 在 Linux 服务器或 WSL2 上一条命令搭起本地 LLM 服务
- 给团队部署带文档检索的私有网页聊天
- 把多个本地模型统一到单个 OpenAI 兼容 API 地址
- 在下载模型前核查文件安全性与 GPU 适配

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: llmserver is a single bash script. It installs and runs **llama.cpp**, **vLLM** and **Ollama** for you. Before a mod
> L22: - **One script.** No Docker, no sudo, no system packages, no system Python.
> L24: - **Safe by default.** The engines run in a sandbox with a clean environment. Models must pass security checks befo

## 星数曲线

```mermaid
xychart-beta
    title "pavansreddy/llmserver 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-24"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-03 18 → 2026-12-24 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `5c92170a06ac` · [字段定义](../../DATASET.md)*
