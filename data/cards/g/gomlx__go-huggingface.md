# gomlx/go-huggingface

⭐ 95 · Go · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/gomlx/go-huggingface) · 组织维护

**Go 库：从 HuggingFace Hub 下载模型/数据集并做分词与转换**

面向 Go 开发者的 HuggingFace Hub 工具库，由多个独立组件构成：hub 包提供仓库信息查询、文件下载，与官方 HuggingFace Python 库共享缓存格式；tokenizers 提供纯 Go 的 SentencePiece 等分词实现，可选接入 Rust 版 daulet/tokenizers；models/transformer（实验性）读取模型配置与权重并动态构建 GoMLX 计算图；另支持 parquet 数据集下载扫描与句子分桶填充。配套 hubinfo CLI 工具与嵌入模型二进制、checkpoint 导出等功能。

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

- hub 包与官方 Python huggingface-hub 共享缓存格式
- 纯 Go SentencePiece 分词，可选 Rust 版 daulet/tokenizers
- 句子分桶（bucket）批处理策略与最大延迟配置
- 模型仓库可用 go:embed 嵌入 Go 二进制分发

## 适用场景

- 在 Go 项目中下载并管理 HuggingFace 模型与数据集
- 微调后将配置与分词器导出到 checkpoint 实现离线分发
- 为句向量与文本生成构建基准测试
- 将模型文件打包进 Docker 或版本控制

## 场景标签

 · 领域:机器学习基础设施

## 证据(README 行号)

> L11: Simple APIs for **downloading** (`hub`), **tokenizing** (`tokenizers`), (**experimental**) **model conversion** (`m
> L14: Each component is independent, and only depends on what it needs -- `hub` has no dependency on `GoMLX`, `tokenizers
> L238: The `models/transformer` package allows downloading and inspecting HuggingFace transformer models, reading their c

## 星数曲线

```mermaid
xychart-beta
    title "gomlx/go-huggingface 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-12-02", "2026-12-06", "2026-12-18"]
    y-axis "stars" 92 --> 96
    line [93, 94, 95, 95]
```

2026-11-19 93 → 2026-12-18 95（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `24c174e80ee1` · [字段定义](../../DATASET.md)*
