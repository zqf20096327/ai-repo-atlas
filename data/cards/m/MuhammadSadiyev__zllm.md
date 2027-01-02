# MuhammadSadiyev/zllm

⭐ 44 · C · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/MuhammadSadiyev/zllm) · [官网](https://huggingface.co/xabarquti) · 个人维护

**C/CUDA 本地 LLM 推理运行时：6GB GPU 跑 7B 并提供 SSD 文档问答**

以单个 C 文件实现、配合 CUDA 运行时库的本地推理引擎，无需 Python/PyTorch 与 CUDA Toolkit 编译，通过 make 构建后加载 Hugging Face 上的 .zllm 量化模型（当前限定 Qwen2.5 0.5B–7B 家族），支持 CPU（AVX2/AVX-512）与 NVIDIA GPU（sm_70+，draft/chunk-8 prefill 需 sm_80+），使用 0.5B draft 模型做无损投机解码。另含可选 Python 原型的 SSD 文档记忆：一次性索引 txt/md/pdf 后缓存 KV 到 SSD，提供 ask 命令与 OpenAI 兼容 API server。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 单 C 文件构建，运行时加载 NVIDIA 驱动与 libnvrtc，无需 nvcc 编译
- 0.5B draft 模型投机解码，README 标称 7B GPU 上最高 102 tok/s
- SSD KV-cache 文档索引，索引一次后重复问答无需重读文档
- zllm serve 提供兼容 OpenAI 的 API 服务

## 适用场景

- 在 6GB 显存的笔记本 GPU 上本地运行 7B 模型对话
- 对本地文档建立索引后离线做快速问答
- 通过本地 OpenAI 兼容接口为其他应用提供推理服务

## 场景标签

`推理引擎` `RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5: **Fast local AI in C & CUDA — run 7B models on a 6 GB laptop GPU**
> L15: Zero Python, zero PyTorch, no `nvcc` / CUDA Toolkit build needed *(Linux / Windows x86_64 CPU + NVIDIA GPU; `--gpu`
> L64: - `zllm-run` currently targets the `Qwen2.5` family (`0.5B`–`7B`, `.zllm` format) on x86_64 CPU (`AVX2` / `AVX-512`

## 星数曲线

```mermaid
xychart-beta
    title "MuhammadSadiyev/zllm 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 30 --> 45
    line [31, 43, 44, 44]
```

2026-12-28 31 → 2027-01-02 44（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `5973d7197909` · [字段定义](../../DATASET.md)*
