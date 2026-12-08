# KuOnoda/AutoRef

⭐ 37 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/KuOnoda/AutoRef) · 组织维护

**面向研究者的图像生成 harness 自动优化方法官方实现**

论文 “Harness Optimization for Agentic Multi-Reference Image Generation” 的官方实现：在生成模型与推理模型均冻结不训练的前提下，由编码代理自动重写协调两者的外围程序（harness）。因 VLM 评分噪声，采用任务分离与 Beam Search 保留多个候选防止丢失。配套 AutoRef-Harness 以参考图定位提示改写、多样化草稿、失败感知选择与投诉导向修订四步生成图像，提供 MultiBanana 基准评测脚本；需要 48GB CUDA GPU、OpenAI API key，搜索功能还需 Claude Code CLI 与 Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无需训练：冻结生成器与推理模型，由编码代理优化 harness
- Task Separation + Beam Search 抑制 VLM 评分噪声导致的候选丢失
- 支持三种生成器：flux-klein-4b/9b 与 qwen-image-edit-2511，可跨参考数与模型迁移
- 提供 MultiBanana 官方裁判（Qwen3-VL-8B，五维 1-10 分）评测脚本

## 适用场景

- 复现论文中 harness 自动优化搜索实验
- 在多参考图文生图任务上评测不同生成器
- 以不同编码代理（--proposer manual）运行搜索循环

## 场景标签

`编码 Agent` `模型评测` `图像生成` · 领域:编码与开发

## 证据(README 行号)

> L21: **AutoRef** is the first **harness optimization** method for image generation. Keeping both the image generator and
> L23: The resulting **AutoRef-Harness** substantially boosts `FLUX.2 [klein] 4B` on the MultiBanana benchmark, being comp
> L43: ### 🛠️ Setup

## 星数曲线

```mermaid
xychart-beta
    title "KuOnoda/AutoRef 星数(近 5 点)"
    x-axis ["2026-11-08", "2026-11-16", "2026-11-19", "2026-11-22", "2026-12-08"]
    y-axis "stars" 33 --> 38
    line [34, 35, 36, 37, 37]
```

2026-11-08 34 → 2026-12-08 37（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `16a17cdaf475` · [字段定义](../../DATASET.md)*
