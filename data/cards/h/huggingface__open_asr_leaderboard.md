# huggingface/open_asr_leaderboard

⭐ 302 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/huggingface/open_asr_leaderboard) · 组织维护

**ASR 模型公开评测排行榜：跨数据集对比语音识别准确率**

维护 Open ASR Leaderboard 的评测代码：在 Hugging Face Hub 的公开基准（英语短音频、长音频、多语言、实体恢复等）上运行 ASR 模型转录并计算 WER/CER/RTFx，结果展示在托管于 hf-audio/open_asr_leaderboard 的 Gradio Space 上。评测通过 Hugging Face Jobs 在固定的 Docker 镜像与硬件（H200）上执行以保证可复现性；每个模型家族有独立镜像与 run_eval.py 入口，另含基准拟合检测脚本与私有集复评流程。使用者需具备 HF 账号、额度与存储桶。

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

- 覆盖英语短/长音频、多语言（含中文按 CER 计分）与实体恢复等多类基准
- 通过 HF Jobs + 固定 Docker 镜像保证评测可复现
- 每个模型家族有独立的容器镜像与 run_eval.py 评测入口
- 提供 benchmark_fitting 脚本检测模型是否过拟合测试集参考文本

## 适用场景

- 为候选 ASR 模型在各公开基准上跑统一评测并对比 WER
- 提交模型参与排行榜并接受私有测试集评估
- 在归一化规则变更后对已有转录清单重新评分

## 场景标签

`模型评测` `语音识别` · 领域:评测与运维

## 证据(README 行号)

> L3: This repository contains the code for the Open ASR Leaderboard. The leaderboard is a Gradio Space that allows users 
> L31: English short-form, English long-form, and multilingual evaluations use Hugging Face Jobs to guarantee reproducibil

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `399ddcf97e16` · [字段定义](../../DATASET.md)*
