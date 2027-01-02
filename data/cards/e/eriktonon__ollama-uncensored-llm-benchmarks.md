# eriktonon/ollama-uncensored-llm-benchmarks

⭐ 31 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/eriktonon/ollama-uncensored-llm-benchmarks) · [官网](https://eriktonon.github.io/ollama-uncensored-llm-benchmarks/) · 个人维护

**52 个去审查化 Ollama 本地模型的基准评测与本地 Agent 配置套件**

对发布于 ollama.com/eriktonon 的 52 个定制 GGUF/LoRA 模型构建进行实证评测的套件：采用 temperature=0、seed=42 的确定性评分，覆盖 14 点系统与密码学评分表、6 项反幻觉审计、THINK_LEN=0 零拒绝门与 39x10 RouterBench 执行评分。附带按 VRAM 档位的 Agent 配置（LiteLLM/Continue.dev/RooCode/Cline）、GGUF 头部补丁配方、Rust 基准 CLI 与交互式 VRAM 计算器。评测在多档 NVIDIA GPU 上执行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 46 个 LLM/VLM 构建的确定性基准矩阵（精度、幻觉率、解码吞吐、VRAM）
- 按 GPU/统一内存档位给出模型选型与一行启动命令
- GGUF v3 头部 THINK_LEN=0 二进制补丁配方与 Modelfile
- Rust 编写的可复现本地 GPU 基准 CLI 与 5 道 CI 验证门

## 适用场景

- 按我的显卡 VRAM 档位挑选合适的本地去审查化模型
- 为 RooCode/Cline/Continue/LiteLLM 导入现成本地 Agent 配置
- 给 GGUF 文件打补丁去掉 <think> 延迟停顿
- 查阅各模型在不同 GPU 上的精度与幻觉审计结果

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: Empirical evaluation suite and local agent engineering toolkit for the **52 custom-abliterated, `THINK_LEN=0` GGUF-p
> L11: Every image is graded deterministically (`temperature = 0.0`, `seed = 42`) across an **Objective 14-Point Systems &
> L16: |**Drop-In Local Agent Toolkits (`toolkits/`)**|Ready-to-import configs for **LiteLLM Router**, **Continue.dev**, *

## 星数曲线

```mermaid
xychart-beta
    title "eriktonon/ollama-uncensored-llm-benchmarks 星数(近 3 点)"
    x-axis ["2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 24 --> 32
    line [25, 31, 31]
```

2026-12-27 25 → 2027-01-02 31（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `77adaec1da4f` · [字段定义](../../DATASET.md)*
