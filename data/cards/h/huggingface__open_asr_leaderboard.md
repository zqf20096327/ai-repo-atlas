# huggingface/open_asr_leaderboard

⭐ 296 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/huggingface/open_asr_leaderboard) · 组织维护

**ASR 模型排行榜：对比模型在多数据集上的识别准确率**

Hugging Face 官方的语音识别（ASR）排行榜及其评测代码仓库。排行榜以 Gradio Space 形式托管，允许用户对比各 ASR 模型在英语短/长音频、多语言（含中文 FLEURS/AISHELL-1，按 CER 计分）及实体恢复基准上的 WER 表现。评测通过 Hugging Face Jobs 在固定硬件（Nvidia H200）与 Docker 镜像中运行以保证可复现；各模型家族有独立 run_eval.py 与依赖文件，支持本地评测与基准拟合（过拟合检测）脚本。提交模型需通过 PR 并含清单流程，维护者还会在私有数据集上追加评估。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖英语短/长音频、多语言与 CTEM 实体恢复等多类基准
- 通过 HF Jobs 在统一硬件与 Docker 镜像中运行以保证可复现
- 每个模型家族提供 run_eval.py 入口与本地评测依赖文件
- 提供 benchmark_fitting 脚本检测模型对测试集参考文本的过拟合

## 适用场景

- 为语音识别任务挑选在特定语言/领域数据集上表现合适的模型
- 复现或贡献 ASR 模型的基准评测结果
- 检测候选模型是否在测试集参考文本上过拟合

## 场景标签

`模型评测` `语音识别` · 领域:评测与运维

## 证据(README 行号)

> L3: This repository contains the code for the Open ASR Leaderboard. The leaderboard is a Gradio Space that allows users 
> L30: English short-form, English long-form, and multilingual evaluations use Hugging Face Jobs to guarantee reproducibil

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/open_asr_leaderboard 星数(近 10 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-19"]
    y-axis "stars" 285 --> 297
    line [286, 287, 288, 289, 290, 291, 292, 294, 295, 296]
```

2026-11-20 286 → 2026-12-19 296（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `8b2b00367c47` · [字段定义](../../DATASET.md)*
