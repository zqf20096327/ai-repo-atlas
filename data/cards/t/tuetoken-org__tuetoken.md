# tuetoken-org/tuetoken

⭐ 11 · Rust · MIT · 推送 2026-12-05 · [GitHub](https://github.com/tuetoken-org/tuetoken) · 组织维护

**面向 LLM 开发者的高速 BPE 分词器，兼容 transformers.AutoTokenizer**

以 Rust 为核心、Python 调用的 BPE 分词库，可加载模型自带 tokenizer.json 并复现分词结果（支持 chat template、padding、截断、Whisper 时间戳）。提供与 transformers.AutoTokenizer 同名 API 的替换入口，并原生加载 OpenAI/tiktoken 编码；通过 vLLM 插件入口或 patch_transformers() 接入现有推理/训练管线。README 声明无法精确复现的分词器在加载时抛错（fails closed）。含 Apple M4 Max 与 Ubuntu Zen 4 上的基准数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 transformers.AutoTokenizer 的 drop-in 替换入口
- 通过 vLLM general_plugins 入口零改动接入 vLLM serve
- 原生加载 OpenAI/tiktoken 编码（cl100k_base、o200k_base 等）
- O(n) 合并器，长哈希/base64/压缩代码等输入保持线性时间

## 适用场景

- 为 vLLM/SGLang 推理服务加速分词环节
- 批量预处理训练语料并输出 numpy 数组
- 处理 Whisper 语音识别的时间戳编解码

## 场景标签

 · 领域:LLM 基础设施/分词

## 证据(README 行号)

> L5: tuetoken is a BPE tokenizer with a fast, safe Rust core. It is a drop-in replacement
> L38: tuetoken ships a `vllm.general_plugins` entry point, so vanilla upstream vLLM
> L49: For HF `transformers`, SGLang, or custom inference servers, call `patch_transformers()`

## 星数曲线

```mermaid
xychart-beta
    title "tuetoken-org/tuetoken 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-09 10 → 2026-12-12 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `dbe0f00054d9` · [字段定义](../../DATASET.md)*
