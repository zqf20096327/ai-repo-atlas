# ggml-org/convert

⭐ 93 · Shell · 推送 2026-12-19 · [GitHub](https://github.com/ggml-org/convert) · [官网](https://huggingface.co/ggml-org) · 组织维护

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
    title "ggml-org/convert 星数(近 14 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 74 --> 94
    line [75, 77, 79, 80, 81, 83, 84, 85, 87, 88, 91, 92, 93, 93]
```

2026-12-03 75 → 2027-01-02 93（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `f8164bd250dd` · [字段定义](../../DATASET.md)*
