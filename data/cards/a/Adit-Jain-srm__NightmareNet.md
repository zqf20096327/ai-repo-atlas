# Adit-Jain-srm/NightmareNet

⭐ 46 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/Adit-Jain-srm/NightmareNet) · [官网](https://frontend-aj5.vercel.app) · 个人维护

**面向研究者的循环式对抗鲁棒性训练平台**

以 Wake→Dream→Nightmare→Compress 四阶段循环训练模型鲁棒性：监督微调、生成式增强、课程式对抗训练、RSLAD 蒸馏与剪枝，学生模型作为下一轮学习者累积鲁棒性。提供 PyPI 包与 CLI（distort/train/evaluate），支持 NLP 与图像分类（ResNet-18/CIFAR-10），附 FastAPI 后端与 Next.js 前端的 Docker 部署、GitHub Action 鲁棒性门禁，以及签署版 EU AI Act 合规报告生成。开发目标为 4 GB VRAM 笔记本 GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 四阶段睡眠周期训练循环（对抗训练+蒸馏+剪枝）
- pip 安装的 CLI：distort/train/evaluate 命令
- 生成签署版 EU AI Act 合规报告
- GitHub Action 鲁棒性门禁与 Docker/GHCR 部署

## 适用场景

- 为文本或图像分类模型做循环对抗训练以累积鲁棒性
- 在 CI 中用 robustness-check 门禁拦截鲁棒性回退的 PR
- 为高风险 AI 系统生成 EU AI Act 第 15 条合规报告
- 在单张消费级 GPU 上 10 分钟内跑通 SST-2 训练周期

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L13: *A cyclic adversarial training platform that continuously strengthens model robustness through the Wake → Dream → N
> L38: > NightmareNet is not a runtime guardrail (Lakera) or evaluation library (TextAttack). It is a **training paradigm*
> L63: pip install nightmarenet                              # core (CLI + library)

## 星数曲线

```mermaid
xychart-beta
    title "Adit-Jain-srm/NightmareNet 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-12-09", "2026-12-16", "2026-12-23", "2026-12-24"]
    y-axis "stars" 42 --> 47
    line [44, 43, 45, 46, 46]
```

2026-11-25 44 → 2026-12-24 46（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `18051276fb30` · [字段定义](../../DATASET.md)*
