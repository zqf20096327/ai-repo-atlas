# parth-thakre/exl3-rdna4-recipes

⭐ 33 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/parth-thakre/exl3-rdna4-recipes) · 个人维护

**在 AMD RDNA4 GPU 上本地运行 Qwen4 等模型的配方集**

为 AMD RX 9070 XT（16 GB，gfx1201）提供的一组 ExLlamaV3/TabbyAPI 部署配方：通过打过 30 个 RDNA4/Zen 5 补丁的 ExLlamaV3 与 TabbyAPI，在本地运行 Qwen4、Muse-Glimmer-1.5、NemoChonk-Nano-95B、Inkling 2 Mini 等模型，支持 DFlash2 与自适应 MTP 投机解码、视觉、工具调用与原生 1M 上下文。提供 Docker/Podman 容器、Windows 11 WSL2、宿主机源码三种安装路径，并给出面向编码代理的复制的提示词。README 附带基准测试表与排障文档。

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

- 提供容器（Docker/Podman）、WSL2、宿主机源码三种安装路径
- 启动 OpenAI 兼容 API（127.0.0.1:8096）与网页聊天界面
- 基于打补丁的 ExLlamaV3 与未修改的 TabbyAPI，含 DFlash2/MTP 投机解码与 1M 上下文
- README 附各模型吞吐/预填充基准表与 GPU/内存配置配方

## 适用场景

- 在 RX 9070 XT 上本地运行 Qwen4 等模型并暴露 OpenAI 兼容 API
- 通过 WSL2 在 Windows 11 上部署本地模型服务
- 让编码代理按 README 提示词自动完成部署

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L14: Linux with Docker or Podman — no host ROCm or Python needed. Starts an OpenAI-compatible API at `http://127.0.0.1:8
> L95: Built on patched ExLlamaV3 (`dev` `62258151`, `v1.7.5` + 53 commits) and unmodified TabbyAPI (`e0a192d8`). The tabl

## 星数曲线

```mermaid
xychart-beta
    title "parth-thakre/exl3-rdna4-recipes 星数(近 13 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 14 --> 34
    line [15, 17, 18, 19, 20, 21, 22, 23, 24, 26, 30, 33, 33]
```

2026-12-04 15 → 2026-12-26 33（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `4806927adbc9` · [字段定义](../../DATASET.md)*
