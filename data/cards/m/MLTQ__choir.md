# MLTQ/choir

⭐ 3 · C++ · MIT · 推送 2026-12-25 · [GitHub](https://github.com/MLTQ/choir) · 个人维护

**1.15B 复数式 Transformer 模型与原生 CUDA/Qt6 运行与可解释性工作台**

Choir-1.15B 是一个 1,145.4M 参数的复数式循环语言模型（Toroid Transformer v2 + 九个耦合 SwiGLU Muse，仅 10 个独立层共享主干），在约 23.5B token 上训练；权重发布在 Hugging Face。配套一个零 Python 依赖的 C++/CUDA + Qt6 原生桌面程序，提供 8 标签页工作台：token 流式生成、多自分支记忆、注意力热图、EGV 引导、PDF 语料继续训练、3D surprisal 可视化与情感转向量控制；可编译为单个约 1.7MB 二进制，并内置 OpenAI 兼容 HTTP API。构建目标为 sm_75/sm_89 CUDA 架构。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1.15B 参数模型仅用 10 个独立层共享主干 + 九个私有 SwiGLU Muse
- 零 Python/PyTorch 的原生 C++/CUDA + Qt6 桌面运行器，编译为约 1.7MB 单二进制
- 8 标签页 mechinterp 工作台：注意力热图、3D Surprisal Sphere、情感 8 轴转向量
- 内置 OpenAI 兼容 HTTP API（/v1/chat/completions 等 16 个端点）

## 适用场景

- 在本地 GPU 上以原生 CUDA 运行和流式生成 Choir 模型
- 逐层观察注意力质量、surprisal 路径与 Muse 路由等机制可解释性
- 用 PDF/MD/TXT 语料在原生 CUDA 上继续训练 strand 参数
- 通过 OpenAI 兼容 API 在本地部署推理服务

## 场景标签

`推理引擎` `微调` · 领域:训练与推理

## 证据(README 行号)

> L5: **Choir-1.15B** is a `1,145.4M`-parameter recurrent plural language model (`Toroid Transformer v2 + Nine Coupled Swi
> L31: Zero Python. Zero PyTorch. Zero virtualenvs. Everything — SafeTensors mmap loading, SmolLM2 byte-level BPE tokeniza
> L51: - **8-Tab Native Desktop Workbench (Qt6 Quick + Omarchy live theme)**:

## 星数曲线

```mermaid
xychart-beta
    title "MLTQ/choir 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `63680fc97aeb` · [字段定义](../../DATASET.md)*
