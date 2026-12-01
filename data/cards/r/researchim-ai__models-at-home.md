# researchim-ai/models-at-home

⭐ 43 · Python · 推送 2026-11-25 · [GitHub](https://github.com/researchim-ai/models-at-home) · 组织维护

**在本地电脑上训练和微调语言/视觉/动作模型的工作室**

开源的本地模型训练工作室，由 Electron/React 界面、Python API 和 ML runtime 组成：支持从零预训练、SFT、LoRA/QLoRA、GRPO 系强化学习，VLM Studio 处理视觉-语言模型，VLA Studio 通过行为克隆训练动作策略，另有 world models 与架构搭建（Model Builder）。运行分 Native（本地 Python）或 Docker 模式；内置 52 个双语教学笔记本，示例可在 CPU 上运行。大规模训练需 NVIDIA GPU 与对应 PyTorch/CUDA 构建。README 为俄文，界面支持俄英双语。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 覆盖 LLM/VLM/VLA/world models 四类训练工作流
- 支持 Full、LoRA、QLoRA 微调与 GRPO/Dr.GRPO/DAPO/SDPO 强化学习
- Model Builder 可视化搭建架构并传输到训练模块
- 内置 52 个可编辑的俄英双语教学笔记本，CPU 即可运行示例

## 适用场景

- 在自己电脑上从零预训练小型语言模型
- 用 LoRA/QLoRA 在私有数据上微调现成模型
- 通过演示数据训练机器人动作策略
- 按论文拆解复现模型结构并做实验对比

## 场景标签

`微调` `模型训练` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L5: Models at Home — открытая студия для обучения моделей на своём компьютере.
> L100: Студия состоит из Electron/React-интерфейса, Python API и ML runtime в каталоге `models-at-home/`.
> L101: Обучение выполняют локальные процессы Python или Docker; это не клиент облачного API.

## 星数曲线

```mermaid
xychart-beta
    title "researchim-ai/models-at-home 星数(近 3 点)"
    x-axis ["2026-10-29", "2026-11-10", "2026-12-01"]
    y-axis "stars" 41 --> 44
    line [42, 43, 43]
```

2026-10-29 42 → 2026-12-01 43（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `09af680a0bd2` · [字段定义](../../DATASET.md)*
