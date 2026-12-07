# gomlx/go-huggingface

⭐ 95 · Go · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/gomlx/go-huggingface) · 个人维护

**Go 开发者下载/分词/转换 HuggingFace 模型与数据集的工具库**

面向 Go 语言开发者的一组库与 CLI，覆盖四个独立组件：hub 提供 HuggingFace Hub 仓库信息读取与文件下载（与 Python huggingface-hub 共享缓存格式）；tokenizers 提供纯 Go SentencePiece 分词器及可选 Rust 分词后端；models/transformer 支持读取模型配置与权重并在 GoMLX 中动态构建计算图（实验性）；datasets 支持 parquet 格式数据集下载与扫描。另提供 bucket 库按长度分桶批量填充句子，以及 hubinfo、benchmark_embed、benchmark_generate 等命令行工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- hub 下载与 Python huggingface-hub 共享缓存格式
- 支持模型规格语法 owner/repo@revision:variant，可选取 GGUF 量化变体
- 支持 //go:embed 将模型仓库嵌入编译后的 Go 二进制
- checkpoint 可导出配置与分词器文件，实现离线分发

## 适用场景

- 在 Go 服务中下载并缓存 HuggingFace 模型与数据集
- 为 GoMLX 训练/推理导入 transformer 模型权重
- 批量分词并分桶以减少 padding、控制在线延迟

## 场景标签

 · 领域:机器学习基础设施/模型工具链

## 证据(README 行号)

> L11: Simple APIs for **downloading** (`hub`), **tokenizing** (`tokenizers`), (**experimental**) **model conversion** (`m
> L14: Each component is independent, and only depends on what it needs -- `hub` has no dependency on `GoMLX`, `tokenizers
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `b44d9bec5ab9` · [字段定义](../../DATASET.md)*
