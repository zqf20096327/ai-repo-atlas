# Quartermaster-Labs/Quartermaster

⭐ 92 · Go · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Quartermaster-Labs/Quartermaster) · [官网](https://quartermaster-labs.github.io/Quartermaster/) · 组织维护

**本地 GPU 多模型推理管理器：自动算参数并按需热切换**

在自有机器上运行 AI 模型的本地服务：读取 GGUF 文件头与剩余 VRAM，自动计算上下文长度、GPU 层数、KV cache 等启动参数，并按请求加载/卸载模型，将所有模型置于一个兼容 OpenAI 与 Anthropic 的 API 之后。模型由 llama.cpp、stable-diffusion.cpp、whisper.cpp、vLLM 等引擎执行。内置家庭聊天应用（文本、图像、视频、语音、音乐、3D、转写）。以安装包、Docker 镜像或源码构建提供，MIT 许可，无遥测。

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

- 读取 GGUF 头与可用 VRAM，自动计算启动参数并允许覆盖
- OpenAI 与 Anthropic 兼容 API，按请求热切换模型并持久化 KV cache
- 自动下载适配引擎，多 GPU 合并为一个显存预算
- 内置多用户聊天应用覆盖文本/图像/视频/语音/音乐/3D

## 适用场景

- 在同一台 GPU 机器上管理多种类型模型的加载与切换
- 给 Open WebUI、Cline、Claude Code 等客户端统一提供本地 API
- 家庭成员通过各自的登录使用本地聊天、画图与语音功能

## 场景标签

`推理引擎` `聊天机器人` `图像生成` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L23: Quartermaster runs AI models on your own computer. Point it at your models folder: it works out what
> L27: - **For your tools:** one OpenAI- and Anthropic-compatible API in front of every model you have.
> L31: It is one program and one config file. The models themselves run in the engines you already know

## 星数曲线

```mermaid
xychart-beta
    title "Quartermaster-Labs/Quartermaster 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-13", "2026-12-16", "2026-12-21", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 30 --> 97
    line [35, 36, 37, 38, 39, 40, 44, 60, 66, 84, 92]
```

2026-12-02 35 → 2026-12-31 92（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `5ceb78ff7984` · [字段定义](../../DATASET.md)*
