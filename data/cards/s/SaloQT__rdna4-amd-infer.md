# SaloQT/rdna4-amd-infer

⭐ 39 · C · 推送 2026-12-08 · [GitHub](https://github.com/SaloQT/rdna4-amd-infer) · [官网](https://saloqt.github.io/rdna4-amd-infer/) · 个人维护

**在 RX 9070 XT 上本地运行 GGUF 大模型的推理引擎**

面向 AMD RDNA4（gfx1201）显卡的本地 LLM 推理项目：在 hanw/amd.c 基础上移植并提供 315 个自定义 gfx1201 GPU 内核，读取 GGUF 模型权重（Inkling-2-Mini、Saluki-27B 等），通过自带 ie-serve 服务器以 OpenAI 兼容 API 输出生成结果，支持流式输出、工具调用与图像输入。Windows 可用用户态 ROCm wheel 免系统级 ROCm 安装，Linux 需 ROCm + AMD clang 从源码编译。README 提供多档上下文配置脚本与基准数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 315 个自定义 gfx1201 内核，基于 hanw/amd.c 移植
- ie-serve 提供 OpenAI 兼容 API（/v1/chat/completions、流式、工具调用）
- DSpark 投机解码下 16 GB VRAM 支持 256K 填充上下文
- Windows 免系统 ROCm 安装，用用户态 ROCm wheel 构建

## 适用场景

- 在 RX 9070 XT 上本地跑 GGUF 量化模型
- 给 Open WebUI、Cline、OpenAI SDK 等客户端提供本地推理后端
- 长上下文（128K-256K）本地会话场景

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L1: # rdna4-amd-infer: Local LLM Inference on the AMD Radeon RX 9070 XT (RDNA4 / gfx1201)
> L3: **Inkling-2-Mini 26B IQ3_XXS / Saluki-27B Qwen3.8 IQ2-mix using a 16 GB RX 9070 XT, No ROCm install.** Inkling-2-Min
> L17: - **Drop-in server:** `ie-serve` speaks the OpenAI API (`/v1/chat/completions`, streaming, tool calls) and works wi

## 星数曲线

```mermaid
xychart-beta
    title "SaloQT/rdna4-amd-infer 星数(近 18 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 11 --> 41
    line [13, 15, 20, 22, 26, 28, 29, 30, 32, 34, 35, 34, 35, 37, 38, 37, 38, 39]
```

2026-11-28 13 → 2026-12-27 39（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `7528c0434fea` · [字段定义](../../DATASET.md)*
