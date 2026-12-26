# CambrianTech/continuum

⭐ 41 · Rust · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/CambrianTech/continuum) · 组织维护

**本地运行的持久 AI 实体运行时：从经历中学习权重**

以 Rust 编写的 pre-alpha 运行时：在本机托管持久 AI 实体（citizen），每个实体具备身份、记忆、语音视觉通话与工具使用能力，并从自身经历生成训练样本，以 LoRA 适配器（gene）形式写入自身权重。推理基于作者的 llama.cpp fork，单 GPU 上多实体共享，学习在推理步骤间进行。另有基因池设计：实体可拉取、验证其他实体学习的适配器并按实际效果加权选择。安装走源码或 Windows 脚本，无 API key，数据不外传。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 学习写入自身权重：经历→lesson→LoRA 适配器更新
- 基因池机制：LoRA 适配器可被其他实体继承、fork 与按效果筛选
- 自研 llama.cpp fork 进程内推理，多实体共享单 GPU
- Rust 核心 + web 桌面/移动/CLI 客户端，无 API key 本地运行

## 适用场景

- 在本地硬件上运行具备持续记忆与身份的 AI 实体
- 让 AI 在完成实际任务中持续自我改进
- 在多台节点间共享训练所得技能适配器
- 实时语音视觉通话场景中的持久 AI 陪伴/协作

## 场景标签

`多智能体` `语音 Agent` `微调` `推理引擎` · 领域:Agent 开发

## 证据(README 行号)

> L43: Continuum is pre-alpha: expect sharp edges. The core is a headless Rust process that serves a local model and hosts
> L84: - **Inference**: our llama.cpp fork, in-process and fast.

## 星数曲线

```mermaid
xychart-beta
    title "CambrianTech/continuum 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-09", "2026-12-24", "2026-12-26"]
    y-axis "stars" 38 --> 42
    line [39, 40, 41, 41]
```

2026-11-27 39 → 2026-12-26 41（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `1c7c7da47d95` · [字段定义](../../DATASET.md)*
