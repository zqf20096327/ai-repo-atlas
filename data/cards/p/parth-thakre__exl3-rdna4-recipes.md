# parth-thakre/exl3-rdna4-recipes

⭐ 34 · Python · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/parth-thakre/exl3-rdna4-recipes) · 个人维护

**在 AMD RDNA4 GPU 上本地运行多个 LLM 的配方集**

面向 AMD RX 9070 XT（16 GB）等 RDNA4 显卡的本地 LLM 运行配方仓库：基于打过补丁的 ExLlamaV3 与 TabbyAPI，提供 Docker/Podman 容器、Windows 11 WSL2、Linux 主机源码构建三条安装路径，以脚本一键部署并启动 OpenAI 兼容 API 与网页聊天。预置 Qwen4、Muse-Glimmer-1.5、NemoChonk-Nano-95B、Inkling 等模型的量化与上下文预设，附带各模型在指定硬件上的吞吐测量表与调优文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种部署路径：Docker/Podman 容器、Windows WSL2、Linux 主机源码构建
- 启动 OpenAI 兼容 API（127.0.0.1:8096/v1）并附网页聊天界面
- 基于 30 提交的 RDNA4 与 Zen 5 补丁栈（WMMA GEMV、AVX-512 CPU MoE、DFlash2）
- 提供逐模型的上下文/量化预设与吞吐、RAM 需求对照表

## 适用场景

- 在 RX 9070 XT 等 RDNA4 显卡上本地跑 Qwen4、Muse-Glimmer 等模型
- 通过 OpenAI 兼容 API 把本地模型接入自己的应用
- 在 Windows 11 上经 WSL2 调用 AMD GPU 推理
- 为 16 GB/32 GB 内存环境选择合适的模型与量化预设

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **The fastest way to run NemoChonk-Nano-95B, Qwen4, Muse-Glimmer-1.5, Qwen3.8, and Inkling locally on a 16 GB AMD RX
> L14: Linux with Docker or Podman — no host ROCm or Python needed. Starts an OpenAI-compatible API at `http://127.0.0.1:8
> L95: Built on patched ExLlamaV3 (`dev` `62258151`, `v1.7.5` + 53 commits) and unmodified TabbyAPI (`e0a192d8`). The tabl

## 星数曲线

```mermaid
xychart-beta
    title "parth-thakre/exl3-rdna4-recipes 星数(近 13 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-27"]
    y-axis "stars" 14 --> 35
    line [15, 17, 18, 19, 20, 21, 22, 23, 24, 26, 30, 33, 34]
```

2026-12-04 15 → 2026-12-27 34（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3b62b4b704a8` · [字段定义](../../DATASET.md)*
