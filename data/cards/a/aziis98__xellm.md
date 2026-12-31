# aziis98/xellm

⭐ 7 · C · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/aziis98/xellm) · 个人维护

**C 语言编写的独立 LLM 推理引擎，支持 CPU+Intel Arc iGPU 共享执行**

以 C 实现的独立推理引擎，直接加载 GGUF 模型，在 AVX2 x86-64 Linux 笔记本上以 CPU+iGPU 共享内存（Level Zero USM 零拷贝）方式运行：token 生成在 CPU，prompt 处理与视觉编码在 iGPU。支持多种模型与量化格式、推测解码（MTP/NextN/n-gram）、终端聊天（流式 Markdown、工作区读写工具）、图像输入与 OCR，并提供 OpenAI 兼容的本地服务器。作者定位为个人项目与试验台，需从源码编译，依赖 readline/libpng/OpenSSL 等构建工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 Level Zero USM 共享内存实现 CPU+iGPU 零拷贝协同推理
- 支持推测解码（MTP/NextN/n-gram/prompt-lookup）
- 内置 Hugging Face 模型下载、终端聊天与 OCR 功能
- 提供 OpenAI 兼容 /v1 接口的本地服务器

## 适用场景

- 在带 Intel Arc iGPU 的笔记本上本地运行 GGUF 模型
- 终端内与本地模型聊天并处理图片/OCR
- 为本地工具链提供 OpenAI 兼容的推理服务
- 对比不同模型在 iGPU 上的推理吞吐

## 场景标签

`推理引擎` `OCR` · 领域:感知与多模态

## 证据(README 行号)

> L9: **xellm** is a standalone C inference engine for Intel Arc integrated GPUs and AVX2 x86-64 Linux laptops. It loads G
> L45: Running `xellm chat` with no arguments opens an interactive model picker (downloaded models first; pass `--offline`

## 星数曲线

```mermaid
xychart-beta
    title "aziis98/xellm 星数(近 4 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 4 --> 8
    line [5, 6, 7, 7]
```

2026-12-27 5 → 2026-12-31 7（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `55da5b92e62f` · [字段定义](../../DATASET.md)*
