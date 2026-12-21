# stdevMac/colab-forge

⭐ 3 · TypeScript · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/stdevMac/colab-forge) · [官网](https://stdevmac.github.io/colab-forge/) · 个人维护

**把 Colab Pro GPU 变成本地 OpenAI 兼容 API 与 LoRA 训练编排的守护进程**

本地守护进程 + CLI：通过 OpenSSH 隧道连接 Google Colab Pro/Pro+ 的临时 VM（Python 3.13/PyTorch 2.14/CUDA 13.0），在 127.0.0.1:7860 暴露 OpenAI 兼容 /v1 端点、17 工具 MCP 服务器、React 19 Web Studio，并支持 10 个内置 recipe（QLoRA 微调、图像生成、TTS/STT、LLM 服务、视频生成、VLM、embeddings 等）。机制包括双层空闲看门狗自动关停 VM、零 CU 数据预检校验、CostGuard 成本策略；需 Node>=22、pnpm 源码构建并登录 google-colab-cli。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 /v1 网关覆盖 8 种 GenAI 模态，仅需替换 baseURL 即可复用现有 SDK 代码
- 17 工具 MCP 服务器，一条命令为 claude-code/cursor/codex/claude-desktop 自动配置
- 10 个内置 recipe 带 GPU 回退链与 CU/hr 成本估算，双层空闲看门狗自动关停
- Tauri v2 菜单栏托盘应用，5 秒轮询 CU 状态并支持一键停机

## 适用场景

- 在终端直接向 Colab GPU 发起 LoRA 微调并自动下载产物
- 把现有 OpenAI SDK 代码指向 Colab 上的开源模型
- 让 Claude Code/Cursor 等 agent 通过 MCP 调用图像生成、转写等工具
- 托管训练与推理会话，防止 Compute Units 空烧

## 场景标签

`微调` `推理引擎` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L10: Turn your Google Colab Pro/Pro+ GPUs into a local-first **OpenAI-compatible API**, **17-tool MCP server**, **LoRA t
> L12: Everything runs on `127.0.0.1:7860` over private OpenSSH tunnels (`colab ssh --proxy-mode`) to ephemeral Colab VMs 
> L82: - **MCP Endpoint:** `http://127.0.0.1:7860/mcp`

## 星数曲线

```mermaid
xychart-beta
    title "stdevMac/colab-forge 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-21"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-21 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `dbd3b17353fc` · [字段定义](../../DATASET.md)*
