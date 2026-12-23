# offbyonebit/arc-llama

⭐ 22 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/offbyonebit/arc-llama) · 个人维护

**给 Intel Arc GPU 用户提供一条命令运行本地 LLM**

封装 llama.cpp 运行时的一键式本地推理工具：自动检测 Intel Arc GPU（Alchemist/Battlemage/Lunar Lake），安装便携版 Vulkan（默认）或 SYCL 后端的 llama-server，按 VRAM 下载适配模型，并经由路由器提供 Web UI、终端 UI 与 OpenAI/Ollama 兼容 API（端口 11437）。支持每模型单进程驻留、后台自动调优、多 GPU 与投机解码。限制：需 REBAR 启用，无已知 VRAM 预算的核显不提供引导式启动；Alchemist 与 Lunar Lake 暂无原生验证记录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动检测 Arc GPU 并按显存/模型大小生成安全默认参数
- OpenAI 与 Ollama 兼容 API（127.0.0.1:11437）
- 提供 Web UI、终端 UI 与 Hugging Face 模型发现
- 可复用 Ollama / LM Studio 已有模型权重

## 适用场景

- 在 Intel Arc 显卡上一条命令跑通本地大模型推理
- 给 Continue、Cline、SillyTavern 等前端接入 OpenAI 兼容本地端点
- 在 Linux 或 Windows 11 上管理多个 GGUF 模型与运行时配置

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: Arc Llama is the easy way to run llama.cpp on an Intel Arc GPU. It detects your
> L55: - **OpenAI and Ollama compatible APIs** at `http://127.0.0.1:11437/v1/...` and
> L135: - Why not just use Ollama / vLLM?

## 星数曲线

```mermaid
xychart-beta
    title "offbyonebit/arc-llama 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-30", "2026-12-23"]
    y-axis "stars" 19 --> 23
    line [20, 21, 22, 22]
```

2026-11-24 20 → 2026-12-23 22（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c64ba8ed1114` · [字段定义](../../DATASET.md)*
