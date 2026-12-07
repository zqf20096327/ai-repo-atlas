# InternLM/lmdeploy

⭐ 8,168 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/InternLM/lmdeploy) · [官网](https://lmdeploy.readthedocs.io/en/latest) · 组织维护

**面向开发者的 LLM 压缩、部署与服务工具包**

由 MMRazor 和 MMDeploy 团队开发的 LLM/VLM 推理部署工具包，核心功能包括推理、量化（AWQ、KV cache 量化）和多模型分布式服务。提供 TurboMind 与 PyTorch 两个推理引擎，支持 70+ 种 LLM 与 VLM 的离线批推理和在线服务。通过 pip 安装，预编译 wheel 默认基于 CUDA 12.8 构建；默认从 HuggingFace 下载模型，可切换 ModelScope 或 openMind Hub。项目以 Apache 2.0 许可发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TurboMind 与纯 Python PyTorch 双推理引擎
- 支持 weight-only 与 KV cache 量化，4-bit 推理
- 持续批处理、张量并行、CUDA graph 等推理特性
- 支持多模型、多机、多卡推理服务分发

## 适用场景

- 本地或服务器上部署 LLM/VLM 推理服务
- 对模型做 4-bit 量化以降低显存占用
- 多 GPU 环境下运行张量并行推理

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L74: LMDeploy is a toolkit for compressing, deploying, and serving LLM, developed by the MMRazor and MMDeploy teams. It 
> L169: LMDeploy has developed two inference engines - TurboMind and PyTorch, each with a different focus. The former stri

## 星数曲线

```mermaid
xychart-beta
    title "InternLM/lmdeploy 星数(近 22 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 8109 --> 8173
    line [8114, 8134, 8139, 8140, 8141, 8143, 8148, 8149, 8150, 8151, 8153, 8154, 8156, 8157, 8158, 8160, 8162, 8167, 8166, 8167, 8168, 8168]
```

2026-11-07 8,114 → 2026-12-07 8,168（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `39069429af07` · [字段定义](../../DATASET.md)*
