# opktunme/XTLLM

⭐ 18 · C++ · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/opktunme/XTLLM) · 个人维护

**在消费级 AMD GPU 上用 Vulkan 运行超大 MoE 模型的推理引擎**

XTLLM (eXpert-Tier LLM) 是一个实验性、纯文本的 Vulkan 推理引擎，面向在消费级 AMD GPU 上运行超大混合专家（MoE）模型。核心机制是分层内存设计：模型特定工作集驻留 VRAM，预算化的专家层驻留系统 RAM，冷余部分存于 NVMe，长上下文 K/V 状态存放于显式核算的主机内存。支持 Qwen4、DeepSeek V4、Nemotron 3 Nano 等 8 个模型后端，提供统一启动器与 reference/full/fast 三类配置档。限制：仅支持 Windows/RDNA2，为研究预览，权重不随附，形状特化而非通用加载器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层内存层级：VRAM 工作集 + 预算化 RAM 专家层 + NVMe 冷存储
- 单一可执行文件自动检测转换后的模型，支持 --ram-gib/--device-slots 覆盖
- RX 6900 XT 上 Qwen4-35B-A3B Q4 档实测 58.04 tok/s 解码
- fast 配置档显式警示且永不被自动选择

## 适用场景

- 在 RX 6700 XT/6900 XT 等消费级 AMD 显卡上本地运行超 VRAM 容量的 MoE 大模型
- 用系统 RAM 与 NVMe 分摊专家权重，避免多卡方案
- 复现 README 中给出的各模型解码速度与配置档

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L36: XTLLM (eXpert-Tier LLM) is an experimental, text-only Vulkan inference engine for
> L49: > **Status:** Windows/RDNA2 research preview. Greedy text generation is working.
> L80: Requirements are Vulkan 1.3, 64-lane subgroup support, sufficient device-local

## 星数曲线

```mermaid
xychart-beta
    title "opktunme/XTLLM 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-23 18 → 2026-12-22 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `6b7f5e8acbc7` · [字段定义](../../DATASET.md)*
