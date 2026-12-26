# opktunme/XTLLM

⭐ 18 · C++ · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/opktunme/XTLLM) · 个人维护

**在消费级 AMD GPU 上以 Vulkan 运行超大 MoE 模型的推理引擎**

XTLLM (eXpert-Tier LLM) 是一个实验性、纯文本的 Vulkan 推理引擎，面向在消费级 AMD GPU 上运行大型 MoE 与稠密模型。其内存分层机制为：VRAM 保存模型特定工作集，系统 RAM 存放预算化的专家层，其余冷专家留在 NVMe，长上下文 K/V 状态存放在显式记账的主机内存。状态为 Windows/RDNA2 研究预览，源码有意针对特定形状特化，不是通用模型加载器；模型权重不包含在内，仅支持列出的特定模型后端，显卡需 Vulkan 1.3 与 64-lane subgroup 支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 三层内存分层：VRAM 工作集 + 预算化 RAM 专家层 + NVMe 冷专家
- 一个可执行文件自动检测已转换模型，支持 --ram-gib/--device-slots 覆盖
- 覆盖 10 个特定模型的 Vulkan 后端（Mistral 5、Qwen4、DeepSeek-V4 等）
- 附 xtllm bench 固定工作负载基准与逐模型的已验证配置

## 适用场景

- 在 RX 6700 XT/6900 XT 等 RDNA2 显卡上本地运行超出 VRAM 容量的 MoE 大模型
- 复现 README 给出的短上下文解码吞吐基准
- 研究专家分层缓存与主机内存 K/V 管理的实现方式

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L45: XTLLM (eXpert-Tier LLM) is an experimental, text-only Vulkan inference engine for
> L58: > **Status:** Windows/RDNA2 research preview. Greedy text generation is working.
> L89: Requirements are Vulkan 1.3, 64-lane subgroup support, sufficient device-local

## 星数曲线

```mermaid
xychart-beta
    title "opktunme/XTLLM 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-27 18 → 2026-12-26 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `60fd5e62d570` · [字段定义](../../DATASET.md)*
