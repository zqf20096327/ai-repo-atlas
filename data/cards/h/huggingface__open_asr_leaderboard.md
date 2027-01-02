# huggingface/open_asr_leaderboard

⭐ 302 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/huggingface/open_asr_leaderboard) · 组织维护

**ASR 模型准确率对比榜单的评测代码与运行工具**

Open ASR Leaderboard 的代码仓库，榜单以 Gradio Space 形式托管在 Hugging Face 上，用于在多数据集上比较 ASR 模型的准确率（WER/CER/RTFx 等）。评测覆盖英语短音频、长音频、多语言（21 种）及实体恢复等基准；评测通过 Hugging Face Jobs 在统一的 Docker 镜像与指定硬件（H200）上运行以保证可复现性。使用方式包括本地 clone 仓库、配置 HF Hub 账号与存储桶、运行各模型家族的 submit_jobs 脚本；也支持拉取 OCI 镜像本地评测，附带 benchmark fitting（过拟合检测）脚本与引用文献。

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

- 覆盖英语短/长音频、21 种语言多语言基准与实体恢复基准的 ASR 评测
- 通过 HF Jobs 在固定 Docker 镜像与 H200 硬件上运行以保证可复现
- 每个模型家族有独立 Docker 镜像与 run_eval.py 入口，输出 JSONL 预测与 WER/RTFx
- 提供基准过拟合检测（benchmark_fitting）与标准化改动后的重打分脚本

## 适用场景

- 为自研或开源 ASR 模型在公开基准上运行标准化评测
- 查看不同 ASR 模型在多语言、长音频、实体密集场景下的准确率对比
- 评测数据集标准化流程变更后对已有预测结果重打分

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: This repository contains the code for the Open ASR Leaderboard. The leaderboard is a Gradio Space that allows users 
> L42: English short-form, English long-form, and multilingual evaluations use Hugging Face Jobs to guarantee reproducibil

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/open_asr_leaderboard 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-19", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 290 --> 303
    line [291, 292, 294, 295, 296, 298, 302, 302]
```

2026-12-03 291 → 2027-01-02 302（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `5d93a03fb81a` · [字段定义](../../DATASET.md)*
