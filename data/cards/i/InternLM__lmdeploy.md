# InternLM/lmdeploy

⭐ 8,189 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/InternLM/lmdeploy) · [官网](https://lmdeploy.readthedocs.io/en/latest) · 组织维护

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
    title "InternLM/lmdeploy 星数(近 23 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 8158 --> 8191
    line [8160, 8162, 8167, 8166, 8167, 8168, 8170, 8174, 8175, 8176, 8175, 8178, 8177, 8179, 8178, 8180, 8179, 8178, 8180, 8179, 8181, 8184, 8189]
```

2026-12-01 8,160 → 2026-12-30 8,189（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `39069429af07` · [字段定义](../../DATASET.md)*
