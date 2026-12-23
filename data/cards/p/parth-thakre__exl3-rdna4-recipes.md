# parth-thakre/exl3-rdna4-recipes

⭐ 30 · Shell · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/parth-thakre/exl3-rdna4-recipes) · 个人维护

**在 AMD RDNA4 GPU 上本地运行 Qwen4 等 LLM 的配方集**

面向 AMD RX 9070 XT（gfx1201）等 RDNA4 显卡的本地 LLM 运行配方：基于打过 6 个 RDNA4 补丁的 ExLlamaV3 与 TabbyAPI，提供 Docker/Podman 容器、Windows 11 WSL2 和 Linux host 三种安装路径，启动 OpenAI 兼容 API 与 web chat。支持 Qwen4、Muse-Glimmer-1.5、Qwen3.8、Inkling 2 Mini 等模型预设，含 DFlash2 推测解码、视觉与工具调用，README 附单卡性能测量表与故障排查文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种安装路径：Docker/Podman 容器、Windows WSL2 脚本、Linux host 源码构建
- 内置模型预设切换（glimmer/qwen38/inkling 等）与 16 GB RAM 机型的低内存选项
- 6 个 RDNA4 GPU 内核补丁：gfx12 WMMA GEMV、graphed GatedMLP、split-decode attention 等
- 启动 OpenAI 兼容 API（127.0.0.1:8096/v1）与 web chat 界面

## 适用场景

- 在 AMD RX 9070 XT 显卡上本地部署并推理开源大模型
- 通过 OpenAI 兼容 API 把本地模型接入应用或 web chat
- 在 16 GB 内存机器上选择可运行的小型模型配置
- 让编码 agent 按提示词自动完成整套环境搭建

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L1: # exl3-rdna4-recipes
> L93: Built on patched ExLlamaV3 (`7c6c5b1f`, `v1.7.4` + dev) and unmodified TabbyAPI (`993867f`).
> L14: Linux with Docker or Podman — no host ROCm or Python needed. Starts an OpenAI-compatible API at `http://127.0.0.1:8

## 星数曲线

```mermaid
xychart-beta
    title "parth-thakre/exl3-rdna4-recipes 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-23"]
    y-axis "stars" 14 --> 31
    line [15, 17, 18, 19, 20, 21, 22, 23, 24, 26, 30]
```

2026-12-04 15 → 2026-12-23 30（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `ac1a6d03c465` · [字段定义](../../DATASET.md)*
