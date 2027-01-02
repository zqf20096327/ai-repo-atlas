# Tencent-Hunyuan/Hy4.1-flash

⭐ 124 · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/Tencent-Hunyuan/Hy4.1-flash) · 组织维护 · 中文 README

**腾讯开源多模态大模型：文本/图像输入、文本生成的本地与 API 推理**

腾讯发布的 Hy4.1 flash 开源权重模型，总参数 220B（每 token 激活 12B），采用 MoE 架构、混合稀疏/滑窗注意力与 N-gram embedding（Engram），原生接受文本与图像输入并生成文本，上下文窗口最长 1M tokens。权重与 INT4 量化版发布于 Hugging Face、ModelScope、AtomGit；README 提供 Transformers 本地推理、vLLM/SGLang Docker 部署、OpenAI 兼容 API 客户端示例、投机解码 drafter（DFly2.1）、AngelSlim 量化工具与微调流水线指引。许可证为 Tencent Hy License。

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

- 220B 总参数、每 token 12B 激活的 MoE 多模态模型，支持 1M token 上下文
- 提供 INT4 量化版本与 AngelSlim 压缩工具链
- DFly2.1 drafter 共享 KV cache 实现低常数成本投机解码
- 官方 vLLM/SGLang 预构建镜像与 OpenAI 兼容 API 部署

## 适用场景

- 本地部署长上下文多模态推理服务
- 通过 OpenAI 兼容 API 接入应用
- 模型微调与低比特量化压缩实验
- 前端代码生成与文档/表格处理等知识工作

## 场景标签

`多模态` · 领域:感知与多模态

## 证据(README 行号)

> L21: **Hy4.1 flash** is our most cost-effective Hy model to date, featuring 220B total parameters (including 64B Engram 
> L148: * We release **Hy4.1 flash** and **Hy4.1 flash-INT4** as open-weight models on Hugging Face, ModelScope, and AtomG
> L161: Use Transformers to load the model for local inference, or deploy a server and access it through the OpenAI-compat

## 星数曲线

```mermaid
xychart-beta
    title "Tencent-Hunyuan/Hy4.1-flash 星数(近 6 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 38 --> 131
    line [45, 63, 110, 112, 124, 124]
```

2026-12-25 45 → 2027-01-02 124（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `0ca95cfa55b1` · [字段定义](../../DATASET.md)*
