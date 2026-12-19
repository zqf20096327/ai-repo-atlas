# Tencent-Hunyuan/Hy4-flash

⭐ 115 · Python · NOASSERTION · 推送 2026-11-26 · [GitHub](https://github.com/Tencent-Hunyuan/Hy4-flash) · 组织维护 · 中文 README

**腾讯开源图文输入、文本输出的 MoE 模型（220B/12B 激活，1M 上下文）**

腾讯 Hy 系列的开源权重多模态模型：总参数 220B（含 Engram 参数）、每 token 激活约 12B，接受文本与图像输入并生成文本，上下文长度达 1M tokens。架构采用混合注意力（稀疏+滑窗）、LatentMoE 与 N-gram 嵌入，内置 0.85B 的 DFly2 投机解码 drafter。发布 Instruct、FP8 量化与 base 三个版本，提供 Transformers 加载与 vLLM 部署的 OpenAI 兼容 API 两种使用方式，支持 reasoning_effort 推理模式切换。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 220B 总参数、12B 激活的 MoE 架构，1M token 上下文
- 文本+图像输入、文本输出的多模态能力
- DFly2 投机解码 drafter 复用 KV cache，解码速度超 150 tokens/s
- 权重发布于 Hugging Face、ModelScope、AtomGit 三平台

## 适用场景

- 日常生产力任务：深度搜索、文档处理、幻灯片创建
- 简单前端演示与 computer use 任务
- 本地部署后通过 OpenAI 兼容 API 提供图文理解服务

## 场景标签

`多模态` · 领域:感知与多模态

## 证据(README 行号)

> L21: **Hy4 flash** is our most cost-effective Hy model to date, featuring 220B total parameters (including 64B Engram pa
> L184: Use Transformers to load the model for local inference, or deploy a server and access it through the OpenAI-compat
> L209: For API access, start a server using the vLLM deployment instructions, then run the following client example:

## 星数曲线

```mermaid
xychart-beta
    title "Tencent-Hunyuan/Hy4-flash 星数(近 19 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-19"]
    y-axis "stars" 66 --> 119
    line [70, 84, 86, 87, 92, 98, 99, 102, 103, 105, 107, 109, 112, 111, 112, 113, 114, 115, 115]
```

2026-11-20 70 → 2026-12-19 115（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `4cc26d152c6c` · [字段定义](../../DATASET.md)*
