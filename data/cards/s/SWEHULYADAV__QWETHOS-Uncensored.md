# SWEHULYADAV/QWETHOS-Uncensored

⭐ 3 · Jupyter Notebook · 推送 2026-12-02 · [GitHub](https://github.com/SWEHULYADAV/QWETHOS-Uncensored) · 个人维护

**在 Kaggle/Colab 免费 GPU 上跑无审查编码模型的笔记本**

单个 Jupyter 笔记本，默认加载社区版无审查 Qwen 27B（Q4_K_M GGUF）并保留 9B 备用模型，点击 Run All 后在 T4 GPU 上启动基于 llama.cpp 的本地模型服务器，暴露 OpenAI 风格 API（/v1/chat/completions），附带 web 搜索、代码搜索等工具、MCP 支持与 web 控制台，可经 Cloudflare 隧道从本机接入。首次运行约 30-45 分钟；Kaggle 会话约 12 小时后停止，非 24x7 服务；27B、Colab、浏览器自动化与 Telegram 控制尚未完全实测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个笔记本提供 OpenAI 风格 API，兼容 OpenCode、Cursor、Cline、Continue、Open WebUI 等工具
- 为模型添加 web 搜索、页面抓取、代码搜索、仓库读取工具，支持 MCP 服务器
- 后台长任务可经 Telegram 控制（可选）
- 支持 Kaggle/Colab Secrets 配置，无需改代码

## 适用场景

- 在免费 Kaggle/Colab GPU 上自建编码模型的 OpenAI 兼容 API
- 让 Cursor/Cline/Continue 等工具接入自托管模型
- 临时需要带工具调用与 MCP 支持的本地 LLM 服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: QWETHOS is one Jupyter notebook. By default it loads a community uncensored version of Qwen 27B (Q4_K_M), and it kee
> L9: - Starts a local model server (GGUF models, built on llama.cpp) on a T4 GPU
> L10: - Gives you an API with a key, so any OpenAI-compatible tool can connect

## 星数曲线

```mermaid
xychart-beta
    title "SWEHULYADAV/QWETHOS-Uncensored 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-07"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-04 3 → 2026-12-07 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `09a4db4058ca` · [字段定义](../../DATASET.md)*
