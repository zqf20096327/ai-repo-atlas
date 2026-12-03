# gomlx/go-huggingface

⭐ 94 · Go · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/gomlx/go-huggingface) · 组织维护

**Go 库：从 HuggingFace Hub 下载模型、文件、分词器与数据集**

GoMLX 生态下的 Go 库，由多个独立组件组成：hub 包读取 Hub 仓库信息并下载文件（与 Python huggingface-hub 共享缓存格式）、tokenizers 提供多种分词器实现、datasets 支持 parquet 数据集下载与逐条迭代、models/transformer（实验性）可将 HuggingFace transformer 模型配置与权重转换为 GoMLX 计算图。附带 hubinfo、dataset_download 等命令行工具，支持 go:embed 将仓库嵌入二进制、导出配置到 checkpoint 目录以支持微调与离线分发。面向 Go/GoMLX 使用者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- hub 包下载文件并与 huggingface-hub（Python）共享缓存格式
- 多种分词器实现（纯 Go SentencePiece、可选用 Rust 库）及句子 bucket 批处理
- datasets 包支持 parquet 数据集下载、结构体生成与逐条迭代
- 支持 go:embed 嵌入模型仓库与 checkpoint 离线打包

## 适用场景

- 在 Go 项目中下载和缓存 HuggingFace 模型与数据集
- 为 GoMLX 微调流程导出配置与分词器到 checkpoint
- 将模型仓库打包进 Docker/二进制做离线分发
- 读取 parquet 数据集做句子嵌入基准测试

## 场景标签

 · 领域:机器学习基础设施/模型与数据获取

## 证据(README 行号)

> L11: Simple APIs for **downloading** (`hub`), **tokenizing** (`tokenizers`), (**experimental**) **model conversion** (`m
> L193: The `models/transformer` package allows downloading and inspecting HuggingFace transformer models, reading their c

## 星数曲线

```mermaid
xychart-beta
    title "gomlx/go-huggingface 星数(近 6 点)"
    x-axis ["2026-10-31", "2026-11-12", "2026-11-15", "2026-11-16", "2026-12-02", "2026-12-03"]
    y-axis "stars" 91 --> 95
    line [92, 93, 94, 93, 94, 94]
```

2026-10-31 92 → 2026-12-03 94（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `57e234271580` · [字段定义](../../DATASET.md)*
