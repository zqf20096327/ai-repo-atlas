# theiskaa/hedos

⭐ 57 · Rust · MIT · 推送 2026-11-26 · [GitHub](https://github.com/theiskaa/hedos) · [官网](https://hedos.ai) · 个人维护

**本地模型的 headless 运行与 HTTP 网关：扫描、安装并统一供服**

面向本地已有模型的无界面引擎：扫描机器上的 Ollama 存储、Hugging Face 缓存、LM Studio 库与散落的 GGUF/safetensors 文件并统一编目，不移动物理文件；按模型解析到 llama-server、Ollama、OpenAI 兼容端点或 Python sidecar（mlx-lm、diffusers、whisper 等）运行。单二进制加本地 HTTP 网关，兼容 OpenAI/Ollama/Anthropic API 格式，另提供终端 shelf 界面与 coding harness 一键启动。网关绑定 loopback 且不要求 token，README 提示保持本机使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 扫描多来源本地模型并统一编目，不移文件、不建自有权重目录
- 按模型解析运行时：llama.cpp 内置、Ollama 可选、Python sidecar 经 uv 构建环境
- 本地网关兼容 OpenAI、Ollama、Anthropic 三种 API 格式
- hedos launch 一键启动 Claude Code/OpenCode/Aider/Goose/Crush 等编码 harness

## 适用场景

- 把散落在各存储里的本地模型汇总到一个列表统一调用
- 给编辑器、脚本或本机 agent 提供 OpenAI 兼容的本地模型端点
- 用一条命令让编码 harness 接上本地模型
- 转写音频、看图问答、测试模型在本机的内存适配度与速度

## 场景标签

`推理引擎` `模型网关` `语音识别` · 领域:Agent 开发

## 证据(README 行号)

> L11: hedos is a headless engine for the local models already on your machine. It finds them wherever they live, installs
> L15: Each model is resolved to the runtime that serves it: llama-server, Ollama, an OpenAI-compatible endpoint, or a man
> L116: `hedos serve` binds an OpenAI-, Ollama-, and Anthropic-compatible HTTP server to loopback (`127.0.0.1:43367` by de

## 星数曲线

```mermaid
xychart-beta
    title "theiskaa/hedos 星数(近 3 点)"
    x-axis ["2026-10-30", "2026-11-10", "2026-12-02"]
    y-axis "stars" 55 --> 58
    line [56, 57, 57]
```

2026-10-30 56 → 2026-12-02 57（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `753e64e00182` · [字段定义](../../DATASET.md)*
