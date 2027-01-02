# akandr/bc250

⭐ 463 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/akandr/bc250) · 个人维护

**在 AMD BC-250 矿板上运行本地 LLM 的安装与评测指南**

面向 AMD BC-250（Cyan Skillfish APU，Zen 2 + GFX1013，16 GB 统一 GDDR6）的系统化文档：覆盖 BIOS 设置、社区内核补丁解锁 40 个计算单元、Vulkan 推理路径（ROCm 需补丁）、Ollama 与 llama.cpp 安装调优、GPU 降压超频（oberon governor）、内存参数配置，并收录 29 个模型的 tok/s 基准、长上下文检索测试、roofline 分析与图像生成（FLUX.2-klein-9B）章节。代码 AGPL v3，文档 CC BY-SA 4.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 40-CU 社区内核补丁解锁与 Vulkan 推理配置流程
- 29 个模型的生成速度、上下文上限与量化对比基准
- 长上下文 needle 检索测试与 roofline/内存带宽分析
- 附带 Signal 聊天机器人与图像生成服务章节

## 适用场景

- 手上有 BC-250 矿板想跑本地 LLM 的玩家
- 需要统一显存小卡片的 Vulkan 推理调优参考
- 查询低量化 MoE 模型在 16 GB 显存下的实测速度

## 场景标签

`模型评测` `图像生成` `推理引擎` `教程课程` · 领域:评测与运维

## 证据(README 行号)

> L21: > A guide to running large language models on the AMD BC-250, a crypto-mining board built around AMD's Cyan Skillfi
> L91: ## ░░ Contents
> L96: |1|Hardware Overview|Specs, memory architecture, 40 physical CUs|

## 星数曲线

```mermaid
xychart-beta
    title "akandr/bc250 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-31", "2027-01-02"]
    y-axis "stars" 442 --> 463
    line [443, 444, 447, 450, 451, 453, 455, 459, 460, 461, 462, 462]
```

2026-12-03 443 → 2027-01-02 462（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `0e8e00f468dc` · [字段定义](../../DATASET.md)*
