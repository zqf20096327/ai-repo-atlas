# zyyangzy/spark-dashboard

⭐ 3 · Swift · MIT · 推送 2026-12-07 · [GitHub](https://github.com/zyyangzy/spark-dashboard) · [官网](https://zyyangzy.github.io/spark-dashboard/) · 个人维护 · 中文 README

**把 RTX Spark 笔记本变成本地 AI 服务器的自托管控制面板**

面向 NVIDIA RTX Spark（N1X）/DGX Spark 等 GB10 类 Linux 设备的自托管控制面板，将设备转为 24/7 本地 AI 服务器。功能覆盖 GPU/CPU/内存监控、Ollama/vLLM/TensorFold 模型管理与一键部署、OpenAI 兼容的模型路由端点、SSH 管理远程 GPU 服务器、浏览器终端、Docker、Tailscale 网络与 JupyterLab/VS Code/opencode 开发工具，全部经单一端口 11000 暴露。安装脚本使用 systemd 单元；面板自身无登录机制，依赖仅监听 localhost 与自定义请求头防护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 提供 OpenAI 兼容模型路由端点（127.0.0.1:11020/v1），按模型名路由请求
- vLLM 部署失败时读取日志、自动修正配置并最多重试三次
- 全屏 chat 应用驱动 Claude Code/Codex/opencode/Antigravity CLI，支持多 agent 共享会话
- Tailscale 集成：自动生成 https 链接并在 tailnet 内转发 agent 启动的页面

## 适用场景

- 把 RTX Spark 笔记本当 24/7 本地模型服务器管理
- 在浏览器里监控和终止 GPU 进程、部署 vLLM/Ollama 模型
- 通过 Tailscale 从任意设备远程访问终端和 agent 会话
- 用统一界面管理多台 GPU 服务器上的模型与账号

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: A self-hosted control panel that turns an **NVIDIA RTX Spark (N1X) laptop** — or any GB10-class Linux box such as a 
> L22: - **Models**
> L26: - **Model router** — an OpenAI-compatible endpoint at `http://127.0.0.1:11020/v1` that lists every running vLLM / T

## 星数曲线

```mermaid
xychart-beta
    title "zyyangzy/spark-dashboard 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-16"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-13 3 → 2026-12-16 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `7fe1fe0fe8f5` · [字段定义](../../DATASET.md)*
