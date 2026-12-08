# TextGeneratorio/text-generator.io

⭐ 38 · Python · 推送 2026-11-25 · [GitHub](https://github.com/TextGeneratorio/text-generator.io) · [官网](https://text-generator.io) · 组织维护

**自托管或 API 方式的文本/语音/视觉 LLM 服务**

Text Generator 是一个文本与语音生成及理解服务系统：在本机磁盘、内存与 GPU 间平衡多个 7B 模型，通过 API 提供文本生成、语音转文字（基于 Gemma 多模态模型）与语音生成；对包含链接或图片的提示自动做摘要、图像描述与 OCR 数据增强，并用 perplexity 或 MoE 方式在多个模型间选择。支持与 OpenAI 兼容的 API、自托管（Docker/Kubernetes）、PostgreSQL 用户与文档存储，也可购买托管 API 使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多模型平衡：model=best 按各模型 perplexity 打分选择模型
- 提示数据增强：链接摘要、图像 captioning 与 OCR
- OpenAI 兼容 API，附语音转文字与语音生成端点
- 支持 Docker 镜像下载、Kubernetes 部署与完全自托管

## 适用场景

- 自托管一套文本生成与语音转写 API
- 让提示中的网页与图片自动转为文本再生成
- 在本地 GPU 上切换加载多个 Hugging Face 模型

## 场景标签

`语音合成` `语音识别` `OCR` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L6: * Balancing multiple models on the disk, RAM and GPU
> L7: * Serving AI APIs via swapping in AI Networks.
> L12: Text generator can be used via API or self hosted.

## 星数曲线

```mermaid
xychart-beta
    title "TextGeneratorio/text-generator.io 星数(近 2 点)"
    x-axis ["2026-11-08", "2026-12-08"]
    y-axis "stars" 37 --> 39
    line [38, 38]
```

2026-11-08 38 → 2026-12-08 38（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `cd68f7676790` · [字段定义](../../DATASET.md)*
