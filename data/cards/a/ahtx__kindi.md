# ahtx/kindi

⭐ 235 · Python · AGPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/ahtx/kindi) · [官网](https://amirhusain.com/software/kindi/) · 个人维护

**在低成本 GPU 与 CPU 上运行本地 LLM 的推理引擎**

Kindi 是面向低成本 GPU 的自定义语言模型推理引擎，支持从 1 GB 显存的 Quadro K420 到 RTX 50 系列、CMP 170HX、AMD Radeon 及 x86-64 CPU。内置 OpenAI 兼容服务器，提供提示缓存、工具调用、思考模式、投机解码与 MTP 头草拟；通过 kindi use 下载并选择模型，kindi verify 校验输出。提供 Linux/Windows 一键安装脚本，服务器默认监听 127.0.0.1:8093。许可为 AGPL-3.0，另有商业许可。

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

- OpenAI 兼容服务器：提示缓存、工具调用、思考模式、投机解码
- 支持 NVIDIA Kepler 至 RTX 50、CMP 170HX、AMD Radeon 780M/840M/8060S 与 x86-64 CPU
- MTP 头草拟默认开启，greedy 输出可与 llama.cpp token 级一致
- 安装器自动检测显卡并给出推荐配置，下载模型并校验 sha256

## 适用场景

- 用旧款或低显存显卡在本地运行大参数 MoE 模型
- 通过 OpenAI 兼容 API 接入 Open WebUI、LM Studio、Jan 等客户端
- 在无独显的 x86-64 CPU 机器上运行 Bonsai 与 A3B 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: Kindi is a custom inference engine for language models on low-cost GPUs. It runs Prism ML's ternary
> L13: supports AMD Radeon 780M, 840M and 8060S graphics, and x86-64 CPUs. The OpenAI-compatible server has a prompt
> L191: 3. Connect a chat client. Kindi uses the OpenAI API at `http://localhost:8093/v1`. In Open WebUI, LM Studio, Jan o

## 星数曲线

```mermaid
xychart-beta
    title "ahtx/kindi 星数(近 26 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 138 --> 243
    line [146, 152, 154, 157, 158, 159, 173, 184, 190, 191, 196, 197, 199, 203, 208, 210, 212, 211, 213, 216, 218, 228, 230, 232, 235, 235]
```

2026-11-08 146 → 2026-12-08 235（+89）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `b20f9023b6a6` · [字段定义](../../DATASET.md)*
