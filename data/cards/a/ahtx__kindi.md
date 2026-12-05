# ahtx/kindi

⭐ 230 · Python · AGPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/ahtx/kindi) · [官网](https://amirhusain.com/software/kindi/) · 个人维护

**在低价 GPU 与 CPU 上加速本地 LLM 推理的引擎**

Kindi 是面向低价硬件的自定义语言模型推理引擎，支持 NVIDIA Kepler 到 RTX 50 系显卡、部分 AMD Radeon 与 x86-64 CPU。提供 OpenAI 兼容服务器（含 prompt cache、tool calls、thinking mode、speculative decoding）、MTP 头草拟、多卡放置与并行请求，内置安装脚本自动检测显卡并下载模型，本地端口 8093 起，可接入 Open WebUI、LM Studio 等客户端。AGPL-3.0 许可，另有商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 API 服务器，支持 prompt cache、tool calls 与 thinking mode
- 支持从 1 GB 显存的 Quadro K420 到 RTX 50 系及 AMD Radeon 与无 AVX 的 CPU
- MTP 头两 token 草拟与 DSpine/DSpark drafter
- 安装脚本自动检测显卡、校验 sha256 并启动本地服务

## 适用场景

- 在老款或低价 GPU 上运行 30B 级别 MoE 模型
- 本地部署 OpenAI 兼容 API 供现有客户端调用
- 在没有 AVX 的旧 CPU 上运行小模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: Kindi is a custom inference engine for language models on low-cost GPUs. It runs Prism ML's ternary
> L13: supports AMD Radeon 780M, 840M and 8060S graphics, and x86-64 CPUs. The OpenAI-compatible server has a prompt
> L188: 3. Connect a chat client. Kindi uses the OpenAI API at `http://localhost:8093/v1`. In Open WebUI, LM Studio, Jan o

## 星数曲线

```mermaid
xychart-beta
    title "ahtx/kindi 星数(近 25 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 21 --> 249
    line [111, 40, 146, 152, 154, 157, 158, 159, 173, 184, 190, 191, 196, 197, 199, 203, 208, 210, 212, 211, 213, 216, 218, 228, 230]
```

2026-11-02 111 → 2026-12-05 230（+119）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `04590ae0d400` · [字段定义](../../DATASET.md)*
