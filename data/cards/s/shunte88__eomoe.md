# shunte88/eomoe

⭐ 21 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/shunte88/eomoe) · 个人维护

**在 8GB 低显存 GPU 上运行 30B MoE 编码模型的单二进制推理服务器**

单个 Rust 二进制服务器，运行 Qwen3-Coder-30B-A3B（Q4_K_M GGUF）于一块 8GB GPU：专家权重常驻 RAM，使用中的专家缓存到 VRAM，未命中时经 PCIe 流式上传。与 llama-server 线协议兼容，提供 OpenAI Chat/Responses、Anthropic Messages、llama.cpp 原生与 Ollama 四类 HTTP API，Claude Code、Codex 及 OpenAI 客户端无需改动即可连接。安装命令 `eomoe install` 复用既有模型与客户端；支持 Docker（需 nvidia-container-toolkit）与 systemd 部署，提供 SSH 隧道/Tailscale/LAN 远程访问与 API key 认证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 专家缓存：RAM 常驻 + VRAM LRU + 下一层路由预测预取
- 兼容 llama-server 线协议，覆盖 OpenAI/Anthropic/Ollama/llama.cpp 四种 API
- KV cache 前缀复用、JSON Schema 结构化输出、多请求并行与队列
- 提供 Docker 镜像与 systemd 单元两种部署方式

## 适用场景

- 在 8GB 显卡的笔记本/台式机上本地运行 30B 编码模型
- 为 Claude Code、Codex 等 agent 客户端提供本地推理后端
- GPU 服务器部署后经 SSH/Tailscale 供多台机器远程调用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: A single-binary Rust server that runs Qwen3-Coder-30B-A3B (Q4_K_M GGUF, a 30B mixture-of-experts model) on one 8 GB 
> L41: |`POST /api/chat`, `/api/generate`; `GET /api/tags`, `/api/ps`, `/api/version`; `POST /api/show`|Ollama API, for to

## 星数曲线

```mermaid
xychart-beta
    title "shunte88/eomoe 星数(近 7 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-13", "2026-12-18"]
    y-axis "stars" 6 --> 22
    line [7, 14, 17, 19, 20, 21, 21]
```

2026-11-29 7 → 2026-12-18 21（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `627969aacf58` · [字段定义](../../DATASET.md)*
