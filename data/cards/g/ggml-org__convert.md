# ggml-org/convert

⭐ 75 · Shell · 推送 2026-11-26 · [GitHub](https://github.com/ggml-org/convert) · [官网](https://huggingface.co/ggml-org) · 组织维护

**将模型批量转换为 GGUF 并上传 Hugging Face 的自动化流水线**

ggml-org 维护的模型转换流水线：通过 convert.sh 将配置在 models/ 目录中的模型转换为 GGUF 格式并上传至 Hugging Face，要求具备目标组织写权限的 HF_TOKEN。仅在源模型更新时执行转换，README 文件始终更新；ggml-org 组织内模型由 GitHub Actions 工作流每周自动转换，也可通过 hf-job.sh 手动触发。转换默认使用 llama.cpp 最新 master，可用 --llama-commit 指定版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动化流水线：模型转 GGUF 并上传 Hugging Face
- 增量转换：仅当至少一个源模型更新时才转换
- GitHub Actions 每周自动转换，支持手动触发 hf-job.sh
- 可指定 llama.cpp 的 commit（--llama-commit）

## 适用场景

- 为 ggml-org 组织批量维护 GGUF 格式的模型仓库
- 源模型更新后自动生成并发布新的 GGUF 版本
- 通过指定 llama.cpp commit 复现某次转换

## 场景标签

 · 领域:LLM 基础设施/模型格式转换

## 证据(README 行号)

> L5: Automated pipeline for converting models to GGUF format and uploading them to HF.
> L37: - The conversion uses the latest `master` of llama.cpp unless `--llama-commit` is set

## 星数曲线

```mermaid
xychart-beta
    title "ggml-org/convert 星数(近 15 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-18", "2026-11-22", "2026-11-23", "2026-11-29", "2026-11-30"]
    y-axis "stars" 55 --> 76
    line [58, 59, 60, 61, 56, 62, 64, 65, 66, 69, 70, 72, 74, 75, 75]
```

2026-10-28 58 → 2026-11-30 75（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `f8164bd250dd` · [字段定义](../../DATASET.md)*
