# gomlx/go-huggingface

⭐ 95 · Go · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/gomlx/go-huggingface) · 组织维护

**Go 库：下载 HuggingFace/ModelScope 文件、模型与分词器**

GoMLX 生态下的 Go 库，提供三组独立组件：hub 包访问 Hugging Face Hub 与 ModelScope（含中国站）仓库、下载文件并共享 HF 缓存格式；tokenizers 包提供纯 Go SentencePiece 及可选 Rust 加速分词器，附带按长度分桶的 batch 工具；models/transformer 包（实验性）读取 transformer 配置与权重并动态构建 GoMLX 计算图。另提供 hubinfo CLI、嵌入模型的 //go:embed 方案，以及嵌入、文本生成、TTS 基准示例。面向 Go 开发者使用。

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

- hub 包支持 hf://、ms://、ms-cn:// 三种仓库源与统一缓存
- 纯 Go SentencePiece 分词器，另可选用 Rust 实现的 daulet/tokenizers
- bucket 包将句子按长度分桶生成低填充批次，支持最大延迟配置
- hubinfo CLI 支持仓库检视与保存完整本地副本

## 适用场景

- 在 Go 项目中下载并缓存 HuggingFace 模型与数据集
- 从 ModelScope 国内站拉取模型文件
- 对文本做分词并按桶批处理以构建训练/推理流水线
- 将模型仓库嵌入编译后的 Go 二进制做离线分发

## 场景标签

 · 领域:机器学习基础设施/模型获取工具

## 证据(README 行号)

> L11: Simple APIs for **downloading** (`hub`), **tokenizing** (`tokenizers`), (**experimental**) **model conversion** (`m
> L82: **Package**: `github.com/gomlx/go-huggingface/hub`

## 星数曲线

```mermaid
xychart-beta
    title "gomlx/go-huggingface 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-02", "2026-12-06", "2026-12-24"]
    y-axis "stars" 92 --> 96
    line [93, 94, 95, 95]
```

2026-11-25 93 → 2026-12-24 95（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `a5928ace046a` · [字段定义](../../DATASET.md)*
