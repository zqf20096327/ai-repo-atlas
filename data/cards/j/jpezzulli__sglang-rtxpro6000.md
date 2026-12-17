# jpezzulli/sglang-rtxpro6000

⭐ 219 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/jpezzulli/sglang-rtxpro6000) · [官网](https://msoexpert.com) · 个人维护

**在单卡 RTX PRO 6000 上运行 Qwen3.8 长上下文推理的运行时**

Penny Royal 是一个 SGLang 衍生推理运行时，将 Qwen3.8 Flash-Next NVFP4 模型与其 NEXTN 预测头（FR-Spec 投机解码）配对，在单张 NVIDIA RTX PRO 6000 Blackwell 96 GB（SM120）GPU 上提供最高 524,288 token 上下文。机制包括三级会话缓存（GPU/HiCache 系统内存/NIXL NVMe 持久化）、FP8 专家 scale 打包、FlashInfer SM12x MoE 后端，并内置性能测量与验证测试套件。仅支持 ModelOpt NVFP4 格式 checkpoint，不 支持 用户重打包 checkpoint；预构建容器或源码 构建 两种安装途径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 GPU 支持 524,288 token 上下文与 490K 冷检索验证
- 三级会话缓存（GPU/HiCache/NIXL FILE）支持重启后恢复对话状态
- FR-Spec 投机解码与 FlashInfer SM12x NVFP4 专家后端
- 内置验证套件：推理、工具调用、图像、上下文与性能测试

## 适用场景

- 在一张 RTX PRO 6000 上本地运行长对话与编码 agent
- 多次工具调用的工作流中复用缓存避免重处理长会话
- 服务器重启后从磁盘缓存恢复会话继续推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Run long conversations, coding agents, and tool-heavy workflows on one NVIDIA RTX PRO 6000 Blackwell. Penny Royal pa
> L82: |Native|Build the runtime and get the weights, then launch Flash-Next with FR-Spec.|
> L98: |System RAM (HiCache)|Holds reusable state after it leaves GPU memory. The default budget is 32 GB.|

## 星数曲线

```mermaid
xychart-beta
    title "jpezzulli/sglang-rtxpro6000 星数(近 12 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-17"]
    y-axis "stars" 200 --> 221
    line [201, 202, 204, 206, 212, 213, 214, 215, 217, 218, 220, 219]
```

2026-11-18 201 → 2026-12-17 219（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `01b16f2068a4` · [字段定义](../../DATASET.md)*
