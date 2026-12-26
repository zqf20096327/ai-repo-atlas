# gomlx/go-huggingface

⭐ 96 · Go · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/gomlx/go-huggingface) · 组织维护

**Go 库：从 HuggingFace/ModelScope 下载模型、分词器与数据集**

面向 Go 开发者的库与 CLI 工具集，提供四个独立组件：hub 包下载 HuggingFace 与 ModelScope（含中国站）仓库文件并与 Python huggingface-hub 共享缓存格式；tokenizers 包提供 Go 实现的分词器（含 SentencePiece）；models/transformer 提供（实验性）transformer 模型转换；另提供 parquet 数据集下载扫描与句子分桶打包工具。附带 hubinfo CLI、嵌入模型到二进制的 go:embed 支持，以及 MS MARCO 等预生成数据集包。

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

- hub 包支持 hf://、ms://、ms-cn:// 三种仓库前缀，共享 Python huggingface-hub 缓存格式
- 多文件 GGUF 仓库的量化变体选择（:Q4_K_M 等）与默认量化自动挑选
- tokenizers/bucket 包按句子长度分桶批量填充，支持最大延迟配置
- hubinfo CLI 可检查、保存仓库到本地目录，或用 go:embed 编译进二进制

## 适用场景

- 在 Go 项目中下载并缓存 HuggingFace 模型与 tokenizer 文件
- 从 ModelScope 国际站或中国站拉取模型仓库
- 将模型仓库打包进 Docker/离线分发或嵌入 Go 二进制
- 加载 MS MARCO、Dolly 15k、SWE-bench 等数据集做基准测试

## 场景标签

 · 领域:AI 基础设施/模型获取工具

## 证据(README 行号)

> L11: Simple APIs for **downloading** (`hub`), **tokenizing** (`tokenizers`), (**experimental**) **model conversion** (`m
> L117: `hub.Repo` also supports ModelScope (`www.modelscope.ai`) and ModelScope China (`www.modelscope.cn`), so any model
> L14: Each component is independent, and only depends on what it needs -- `hub` has no dependency on `GoMLX`, `tokenizers

## 星数曲线

```mermaid
xychart-beta
    title "gomlx/go-huggingface 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-06", "2026-12-25", "2026-12-26"]
    y-axis "stars" 92 --> 97
    line [93, 94, 95, 96, 96]
```

2026-11-27 93 → 2026-12-26 96（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d9075f6f44fa` · [字段定义](../../DATASET.md)*
