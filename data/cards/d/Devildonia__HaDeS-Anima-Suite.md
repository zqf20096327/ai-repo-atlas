# Devildonia/HaDeS-Anima-Suite

⭐ 3 · Python · MIT · 推送 2026-11-03 · [GitHub](https://github.com/Devildonia/HaDeS-Anima-Suite) · 个人维护

**面向 Anima 模型家族的 25 个 ComfyUI 节点套件**

为 ComfyUI 提供 Anima（MiniTrainDIT + Qwen3-0.6B + Wan 2.1 VAE）家族的节点集：模型/CLIP/LoRA 的分块合并（TIES/DARE/Model Stock/SLERP）、Diffusers/Kohya 等格式的 LoRA 键重映射、LoRA 提取与降秩、NAG 注意力引导、采样器、prompt 辅助节点与遥测检查节点。分块行为与合并预设的效果通过 tools/anima_ablation.py 量测并公布结果文件。安装方式需 ComfyUI 环境，pypi 有发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 34-band 分块索引支持 28L/40L/52L 三种拓扑的按块合并
- 24 规则转换器使 Diffusers/Kohya/OneTrainer/Musubi 格式 LoRA 可加载或合并
- LoRA 提取器经 SVD 将微调转成低秩 LoRA（示例中 4GB→132MB）
- 遥测节点检查 flow-shift、CFG/NAG、分辨率网格与 adapter 保护的一致性

## 适用场景

- 合并多个 Anima 微调模型或 LoRA 并烘焙保存
- 在 ComfyUI 中加载 Diffusers/Kohya 格式的 Anima LoRA
- 用消融脚本量测分块与 LoRA 的实际作用

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: 25 ComfyUI nodes for the **Anima** model family (CircleStone Labs / Comfy Org: `MiniTrainDIT` DiT + `Qwen3-0.6B` tex
> L13: 3. **Diffusers / Kohya / OneTrainer / Musubi key remapping.** ComfyUI does not translate Diffusers-format Anima LoR

## 星数曲线

```mermaid
xychart-beta
    title "Devildonia/HaDeS-Anima-Suite 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-30 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `bcba116404dc` · [字段定义](../../DATASET.md)*
