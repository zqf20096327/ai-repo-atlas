# pavansreddy/llmserver

⭐ 18 · Shell · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/pavansreddy/llmserver) · 个人维护

**一条命令在 Linux 上安装运行本地 LLM 引擎并统一网关管理的 bash 脚本**

单个 bash 脚本，负责安装并运行 llama.cpp、vLLM 和 Ollama 三个引擎：启动前检查模型是否适配 GPU、选定 GPU 与端口、对照 Hugging Face 扫描与 SHA-256 校验文件，并将引擎放入 bubblewrap 沙箱运行。每个模型获得独立的 OpenAI 兼容端点，网关提供统一地址与按需启动/空闲停止。可选装 Open WebUI 团队聊天、沙箱内 Open Terminal 与 SearXNG 私有搜索。无 Docker、无 sudo、无系统 Python，全部内容位于 ~/.llmserver，可一键卸载。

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

- 单脚本安装运行 llama.cpp/vLLM/Ollama，自动选择引擎与 GPU 分配
- 模型启动前安全链路：SHA-256 锚定、HF 扫描、恶意代码/模板读取、strict 模式首次启动前人工批准
- 统一 OpenAI 兼容网关，密钥按角色分离，Ollama 经代理仅放行推理请求
- 支持 Open WebUI 团队聊天（混合 RAG、SearXNG 私有搜索）与沙箱内模型终端

## 适用场景

- 在 Linux 工作站或服务器上一键搭建本地模型推理环境
- 为团队提供带账号管理与文档检索的私有聊天入口
- 通过统一网关让任意 OpenAI 兼容客户端访问多个本地模型
- 以沙箱与校验流程约束下载与运行模型的安全风险

## 场景标签

`RAG` `推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: llmserver is a single bash script. It installs and runs **llama.cpp**, **vLLM** and **Ollama** for you. Before a mod
> L18: - one gateway address for all your models.
> L22: - **One script.** No Docker, no sudo, no system packages, no system Python.

## 星数曲线

```mermaid
xychart-beta
    title "pavansreddy/llmserver 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-26"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-03 18 → 2026-12-26 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `7ac65623b039` · [字段定义](../../DATASET.md)*
