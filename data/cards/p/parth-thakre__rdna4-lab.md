# parth-thakre/rdna4-lab

⭐ 64 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/parth-thakre/rdna4-lab) · 个人维护

**在 AMD RX 9070/9070 XT 上本地运行 LLM 的实验配置与基准集**

面向 16 GB AMD Radeon RX 9070 XT 的本地 LLM 运行项目：以 ExLlamaV3 与 Radiance（含 Wave 3）为推理后端，给出 Muse-Glimmer 1.5、Qwen3.8/4、Inkling 2 Mini、NemoChonk Nano 等模型的量化位宽、KLD、生成/预填充速度、系统内存与显存占用（上下文/槽位）对照表，支持 Desktop 与 Full GPU 两种显存分配模式，大模型可 CPU offload。提供 Linux 下载包、容器与源码运行方式，并附编码代理接入与 Open WebUI 文档。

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

- 按模型/位宽列出 KLD、tokens/s、Prefill 与内存占用对照表
- Desktop 与 Full GPU 两种 16 GB 显存分配模式（上下文/槽位）
- 支持 ExLlamaV3 与 Radiance/Wave 3 推理后端，CPU offload 面向 Intel/AMD 处理器调优
- 提供容器、源码、Host build 多种运行方式及编码代理设置文档

## 适用场景

- 在 RX 9070 XT 上按显存预算选择模型与量化配置
- 对比不同推理后端在本机硬件上的速度与精度损失
- 为本地模型接入编码代理与 Open WebUI

## 场景标签

`推理引擎` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **Run language models locally with ExLlamaV3 or Radiance on a 16 GB AMD Radeon RX 9070 XT.**
> L8: x86-64 Linux with Docker or Podman · Windows 11 with WSL2
> L18: ## Models

## 星数曲线

```mermaid
xychart-beta
    title "parth-thakre/rdna4-lab 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 35 --> 66
    line [37, 44, 54, 64]
```

2026-12-28 37 → 2027-01-01 64（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `fd8b4bd9f5c5` · [字段定义](../../DATASET.md)*
