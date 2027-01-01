# Metacreation-Lab/MIDI-GPT

⭐ 136 · C++ · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Metacreation-Lab/MIDI-GPT) · [官网](https://metacreation-lab.github.io/MIDI-GPT/) · 组织维护

**多轨符号音乐生成 transformer 库：填充小节与可控生成 MIDI**

面向计算机辅助多轨音乐创作的 transformer 模型与 Python 工具链：支持按音乐属性（音符密度、复调性、时值等）全局或逐小节控制生成，可填充已有编排中缺失的小节，或从头自回归生成新轨道。提供 pip 安装、HTTP REST 服务（流式与取消）、实时 OSC 服务器接口，以及基于 PyTorch Lightning 的训练流程。预训练权重从 HuggingFace Hub 加载，权重与代码分别授权，权重仅限非商业研究与教育用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按属性控制（note density、polyphony、key、genre 等）全局或逐小节生成
- 支持 infill 填充缺失小节与从头自回归生成
- 提供 HTTP REST API（流式/取消/多模型）与实时 OSC 服务器
- 四阶段 logit 过滤流水线（top_k/top_p/mask_k/mask_p）

## 适用场景

- 为已有 MIDI 编排补写缺失小节
- 按指定属性从头生成多轨音乐片段
- 在 DAW 或实时演出中通过 OSC 触发逐小节生成
- 在 GigaMIDI 数据上训练自定义音乐模型

## 场景标签

 · 领域:音乐/生成式 AI

## 证据(README 行号)

> L13: A transformer model for **computer-assisted multitrack music composition**.
> L16: - **Generate new tracks** from scratch, conditioned on musical attributes
> L17: - **Steer the output** with attribute controls (note density, polyphony, note duration, and on `prism`/`expressive`

## 星数曲线

```mermaid
xychart-beta
    title "Metacreation-Lab/MIDI-GPT 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-19", "2026-12-21", "2026-12-22", "2027-01-01"]
    y-axis "stars" 122 --> 137
    line [123, 124, 131, 132, 133, 134, 135, 136, 136]
```

2026-12-02 123 → 2027-01-01 136（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `d0ca624bd74d` · [字段定义](../../DATASET.md)*
