# John-Varghese-EH/Vant

⭐ 112 · Rust · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/John-Varghese-EH/Vant) · 个人维护

**把家用 GPU 电脑变成笔记本可远程接入的私有推理服务器**

单二进制的双角色工具：家用 GPU 机器运行 Ollama/LM Studio/ComfyUI 等推理引擎作为主机，笔记本端在 127.0.0.1:11434 起本地回环代理，让 Claude Code、Cursor 等编码代理像使用本地 GPU 一样远程调用。连接经 Noise-XX 加密隧道与 SAS 配对，通过 Cloudflare Quick Tunnel 免端口转发。提供终端 CLI 与各开发工具的预置配置注入。支持 Linux/Windows/macOS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 笔记本本地回环代理（127.0.0.1:11434 与 /v1），编码代理零配置接入
- Noise-XX 加密 + SAS 配对防中间人，Cloudflare 隧道免公网 IP
- Claude Code、Cursor、Aider、Codex CLI 等工具的一键配置注入
- 单二进制支持 Server/Client 双角色，含 mDNS 局域网发现

## 适用场景

- 出门用轻薄本远程调用家里 GPU 电脑跑 70B 模型
- 让 Claude Code/Cursor 走本地模型而不发云端 API
- 多人设备间安全互联做局域/跨网推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7:  P2P GPU compute mesh for local LLMs and terminal coding agents.
> L29: 3. **Transparent local loopback:** Vant runs a local proxy on `127.0.0.1:11434` on your laptop. Coding agents (Clau
> L48: |**Inference Engines**|Ollama, LM Studio, Jan, ComfyUI, Docker compose services|No Ollama installation required on 

## 星数曲线

```mermaid
xychart-beta
    title "John-Varghese-EH/Vant 星数(近 23 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 20 --> 112
    line [27, 50, 55, 58, 60, 62, 66, 67, 72, 74, 75, 77, 78, 75, 77, 79, 84, 88, 91, 92, 94, 96, 105]
```

2026-11-28 27 → 2026-12-26 105（+78）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `955210174c09` · [字段定义](../../DATASET.md)*
