# huggingface/open_asr_leaderboard

⭐ 302 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/huggingface/open_asr_leaderboard) · 组织维护

**给研究者/开发者对比 ASR 模型在多数据集上准确率的评测榜单**

Hugging Face 官方的开放语音识别（ASR）评测榜单：通过 Gradio Space 展示各模型在英语短音频、长音频、多语言及实体恢复等基准上的 WER/CER/RTFx 结果。评测通过 HF Jobs 在固定的 Docker 镜像与统一硬件（H200）上运行以保证可复现性；模型作者可按贡献流程提交模型，维护者还会在私有测试集上追加评估。仓库提供各模型家族的评测脚本、数据集构建工具、评分 normalizer 及基准过拟合检测脚本，评测需 HF 账号、付费额度与存储桶。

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

- 覆盖英语短/长音频、多语言（含中文 CER）与实体恢复等多类基准
- 经 HF Jobs 在统一 Docker 镜像与 H200 硬件上运行以保证可复现
- 提供每个模型家族的 run_eval.py 入口与可拉取的 OCI 容器镜像
- 支持在评测后仅重打分（normalization 变更无需重跑推理）

## 适用场景

- 提交自己的 ASR 模型参与榜单评测
- 本地复现某个模型在指定数据集上的 WER/RTFx 结果
- 检测模型是否过拟合测试集参考文本

## 场景标签

`模型评测` `语音识别` · 领域:评测与运维

## 证据(README 行号)

> L3: This repository contains the code for the Open ASR Leaderboard. The leaderboard is a Gradio Space that allows users 
> L31: English short-form, English long-form, and multilingual evaluations use Hugging Face Jobs to guarantee reproducibil
> L110: Each model family has a `run_eval.py` entry point, launched on HF Jobs by a `submit_jobs*.sh` script (e.g. `transf

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/open_asr_leaderboard 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-19", "2026-12-31", "2027-01-01"]
    y-axis "stars" 289 --> 303
    line [290, 291, 292, 294, 295, 296, 298, 302]
```

2026-12-02 290 → 2027-01-01 302（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `14104d8c7c34` · [字段定义](../../DATASET.md)*
