# gomlx/go-huggingface

⭐ 95 · Go · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/gomlx/go-huggingface) · 组织维护

**Go 库：从 HuggingFace Hub 下载文件、模型、tokenizer 并转成 GoMLX**

基于 GoMLX 的 Go 库，包含多个独立组件：hub 包下载/查看 HuggingFace Hub 仓库并与 Python 版共享缓存；tokenizers 包提供多种 tokenizer 实现及句子分桶策略（含自动 padding 与延迟配置）；models/transformer 包（实验性）读取模型配置与权重并动态构建 GoMLX 计算图；另支持 parquet 数据集下载扫描与模型嵌入 Go 二进制。模型转换标注为实验性，模型测试文档中列出已验证的模型清单。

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

- hub 包下载 Hub 文件并与 huggingface-hub 共享缓存格式
- tokenizer 支持 Go 原生 SentencePiece 与 Rust 版 daulet/tokenizers
- 句子分桶策略（Power-of-2/Two-Bits 等）支持在线系统的最大延迟配置
- 支持 go:embed 将整个模型仓库嵌入编译后的 Go 二进制

## 适用场景

- 在 Go 项目中下载并缓存 HuggingFace 模型与数据集
- 对句子做分词并按长度分桶构建训练批次
- 将 HuggingFace transformer 模型转换为 GoMLX 运行
- 把模型打包进 Docker 或离线分发目录

## 场景标签

 · 领域:机器学习/模型工具链

## 证据(README 行号)

> L11: Simple APIs for **downloading** (`hub`), **tokenizing** (`tokenizers`), (**experimental**) **model conversion** (`m
> L73: **Package**: `github.com/gomlx/go-huggingface/hub`
> L235: The `models/transformer` package allows downloading and inspecting HuggingFace transformer models, reading their c

## 星数曲线

```mermaid
xychart-beta
    title "gomlx/go-huggingface 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-12", "2026-11-15", "2026-11-16", "2026-12-02", "2026-12-06", "2026-12-07"]
    y-axis "stars" 91 --> 96
    line [92, 93, 94, 93, 94, 95, 95]
```

2026-11-07 92 → 2026-12-07 95（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `8962959a0df2` · [字段定义](../../DATASET.md)*
