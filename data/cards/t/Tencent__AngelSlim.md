# Tencent/AngelSlim

⭐ 1,873 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/Tencent/AngelSlim) · [官网](https://angelslim.readthedocs.io) · 组织维护 · 中文 README

**面向开发者的大模型压缩工具包（量化/投机解码/蒸馏）**

腾讯开源的大模型压缩工具包，将主流压缩算法整合进统一框架，覆盖量化（FP8/INT4/FP4/低比特）、投机解码（DFly/MTP/Eagle3 等）与蒸馏，支持 LLM、VLM、扩散模型与语音模型，适配 Hunyuan、Qwen、DeepSeek 等系列。通过 pip 安装或源码安装，用配置文件或 Python API 启动压缩流程；投机解码训练依赖 git 子模块 AngelSpec，推理后端支持 vLLM、SGLang 与 HuggingFace。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一框架集成量化、投机解码、稀疏注意力、蒸馏等压缩技术
- 覆盖 LLM/VLM/扩散模型/语音模型四类场景
- 支持 Hunyuan、Qwen、DeepSeek、Kimi 等模型的量化
- 投机解码训练框架 AngelSpec 支持 vLLM/SGLang/HuggingFace 多后端

## 适用场景

- 将 Qwen/Hunyuan 等模型量化为 FP8/INT4 以便部署
- 训练投机解码草稿模型加速推理
- 为扩散模型做 FP8 量化与 Cache 加速

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5: A more accessible, comprehensive, and efficient toolkit for large model compression.
> L46: - **Highly Integrated**: This toolkit integrates mainstream compression algorithms into a unified framework, offeri
> L196: - **Multi-backend inference** — vLLM, SGLang and HuggingFace.

## 星数曲线

```mermaid
xychart-beta
    title "Tencent/AngelSlim 星数(近 24 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 1826 --> 1877
    line [1830, 1835, 1845, 1848, 1849, 1851, 1853, 1852, 1855, 1859, 1860, 1863, 1864, 1863, 1865, 1868, 1869, 1868, 1867, 1868, 1869, 1868, 1871, 1873]
```

2026-11-26 1,830 → 2026-12-25 1,873（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `863e53a2885a` · [字段定义](../../DATASET.md)*
