# parth-thakre/exl3-rdna4-recipes

⭐ 33 · Shell · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/parth-thakre/exl3-rdna4-recipes) · 个人维护

**在 AMD RDNA4 GPU 上本地运行指定 LLM 的配置配方**

针对 16 GB AMD RX 9070 XT 的本地推理部署配方集：通过修补版 ExLlamaV3 与 TabbyAPI 提供 OpenAI 兼容 API 与 Web 聊天，覆盖 NemoChonk-Nano-95B、Qwen4、Muse-Glimmer-1.5、Qwen3.8、Inkling 等模型，含 1M 上下文、DFlash2/MTP 投机解码、视觉与工具调用。安装路径含 Docker/Podman 容器、Windows 11 WSL2 脚本与 Linux 主机源码构建（需 ROCm 7.x），另提供交给编码代理执行的一键提示词。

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

- 容器方式无需宿主机 ROCm 或 Python，启动 OpenAI 兼容 API 与 /ui/ 网页聊天
- Docker/Podman、Windows 11 WSL2 脚本、Linux 主机构建三种安装路径
- 28-commit RDNA4/Zen5 补丁栈：gfx12 WMMA GEMV 内核与 AVX-512 CPU MoE
- 附各模型在 RX 9070 XT 上的吞吐与预填充速度实测表

## 适用场景

- 在 RX 9070 XT 上按预设一键跑起 Qwen4 或 Muse-Glimmer-1.5
- 需要 1M 上下文或投机解码的本地 LLM 推理服务
- Windows 11 用户通过 WSL2 部署本地模型 API
- 用编码代理自动完成整套部署流程

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Native **1M context**, **DFlash2** & adaptive **MTP** speculative decoding, vision, and tool calling — up to **4.82×
> L93: Built on patched ExLlamaV3 (`v1.7.5`, `603c31c4`) and unmodified TabbyAPI (`d6c644d`).
> L126: Independent project, not affiliated with ExLlamaV3, TabbyAPI, DFlash2, Mistral AI, Qwen, Thinking Machines, Meta, 

## 星数曲线

```mermaid
xychart-beta
    title "parth-thakre/exl3-rdna4-recipes 星数(近 13 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 14 --> 34
    line [15, 17, 18, 19, 20, 21, 22, 23, 24, 26, 30, 33, 33]
```

2026-12-04 15 → 2026-12-25 33（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `5b46ec828825` · [字段定义](../../DATASET.md)*
