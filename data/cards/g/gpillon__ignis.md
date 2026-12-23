# gpillon/ignis

⭐ 85 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/gpillon/ignis) · 个人维护

**面向编码 agent 的单卡 RTX 本地推理引擎，含 OpenAI 兼容 API**

面向编码 agent 工作负载的单 GPU 推理引擎：专为 NVIDIA RTX 30 系及以上显卡运行 Qwen 系列模型设计（Qwen4-35B-A3B、Qwen3.8-27B、Flash-Next MoE、Qwen-Image-2.1-Turbo 图像生成）。以单个二进制提供 OpenAI 兼容 HTTP API、Playground、监控面板与 Prometheus 指标。针对主 agent 加多个子 agent 并发请求同一张卡的场景：支持 8 条驻留解码通道、分页 KV 缓存按字节预算、会话状态跨请求保留、无需生成 token 的决策接口。按显存档位提供不同量化权重文件（NVFP4、trellis 编码），专家权重不进 VRAM 时从主内存流式读取，最小 12 GB 显存可运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制集成 OpenAI 兼容 API、Playground、监控与 Prometheus 指标
- 支持多模型热切换无需重启，空闲模型 5 分钟后自动卸载释放显存
- 多种量化格式（NVFP4/trellis 编码）适配 12 GB 至 96 GB 不同显存档位
- 指定 model-id 即自动抓取匹配当前显卡的权重文件

## 适用场景

- 在单张 RTX 显卡上本地运行 Qwen 系列大模型服务
- 为编码 agent 及其子 agent 提供本地推理后端
- 本地生成与编辑图像（Qwen-Image-2.1-Turbo）

## 场景标签

`推理引擎` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L5:  A single-GPU inference engine for Qwen4 (the 35B-A3B MoE), Qwen3.8 (the 27B and the 125B Flash-Next MoE) and Qwen-I
> L56: Ignis is a deliberately specialized engine: **Qwen models, on NVIDIA RTX
> L57: cards**. It gives up generality and takes back speed. It serves streaming and
> L149: Take a build from **Releases** — a
> L152: releases are built for compute capabilities 8.6 and 12.0.

## 星数曲线

```mermaid
xychart-beta
    title "gpillon/ignis 星数(近 13 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23"]
    y-axis "stars" 70 --> 86
    line [71, 72, 74, 75, 76, 79, 80, 81, 82, 83, 84, 85, 85]
```

2026-11-24 71 → 2026-12-23 85（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `bdaf4b3f26a1` · [字段定义](../../DATASET.md)*
