# shivam2014/llama-webui

⭐ 10 · Python · 推送 2026-10-28 · [GitHub](https://github.com/shivam2014/llama-webui) · 个人维护

**为任何 OpenAI 兼容后端独立运行 llama.cpp 聊天界面的 Python 代理服务器**

一个 643 行纯标准库 Python 服务器，提供 llama.cpp 预构建的 Svelte 5 聊天界面，并把 /v1/* 请求代理到任意 OpenAI 兼容后端（mlx-lm、llama.cpp、vLLM、Ollama、OpenRouter 等）。功能包括流式输出与 tokens/sec 统计、推理面板、Markdown/KaTeX、会话分支与 JSON 导入导出、文件附件。无 pip 依赖、无 Node.js 构建步骤，git clone 后直接 python server.py 运行；UI bundle 更新需 Node.js。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 643 行 stdlib Python 服务器，零 pip 依赖
- SSE 注入 tokens/sec 统计并桥接后端字段命名差异
- 支持 --vision/--audio 启用图像上传与语音输入
- 服务器端保管后端 API key，不记录不暴露

## 适用场景

- 给 mlx-lm/vLLM/Ollama 等本地后端套上 llama.cpp 的聊天界面
- 自托管一个指向自建 OpenAI 兼容服务的聊天前端
- 无需构建工具链即可快速启动聊天 UI

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L4: **llama.cpp's Web UI, without llama.cpp.** One 643-line stdlib Python server serves the prebuilt Svelte 5 chat inter
> L46: - **API proxy** — every `/v1/*` request is forwarded to `--backend`.

## 星数曲线

```mermaid
xychart-beta
    title "shivam2014/llama-webui 星数(近 2 点)"
    x-axis ["2026-12-28", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-28 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `09d0c1dec7c0` · [字段定义](../../DATASET.md)*
