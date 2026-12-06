# JasonHoku/ComfyUI-Ultimate-Auto-Sampler-Config-Grid-Testing-Suite

⭐ 108 · Python · 推送 2026-11-27 · [GitHub](https://github.com/JasonHoku/ComfyUI-Ultimate-Auto-Sampler-Config-Grid-Testing-Suite) · 个人维护

**ComfyUI 采样器/调度器/CFG 等参数网格化批量测试套件**

由三个 ComfyUI 自定义节点组成的测试与基准工具：Config Builder 构建配置，Sampler Grid 按笛卡尔积批量生成图像网格，Grid Dashboard 以无限画布虚拟滚动浏览数千张结果图。支持多模型/多 LoRA 叠加、CLIP skip、随机种子、智能缓存跳过重复加载、断点续跑、远程 VAE 卸载、注意力后端对比、多机分布式拆分任务，并提供 Revise & Generate 迭代工作流。运行于 ComfyUI 之上，需通过 Comfy Manager 保持 1.9.2 以上版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 笛卡尔积引擎一次生成采样器/调度器/CFG/尺寸/Prompt/LoRA 的全部组合
- 无限画布 dashboard 支持虚拟滚动浏览数千张图像
- 智能缓存与断点续跑：跳过重复加载与已生成图像
- 多 Worker 分布式拆分任务并支持模型同步到 worker

## 适用场景

- 对比不同采样器/CFG 组合找最适合当前模型的参数
- 一次跑多张 checkpoint 与多个 LoRA 叠加的效果网格
- 局域网多台机器分担大批量网格生成

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L9: **A professional-grade benchmarking and "IDE-like" testing suite for ComfyUI.**
> L11: Stop guessing which Sampler, Scheduler, Prompt, Denoise, Model, Lora or CFG value works best. This custom node suit
> L17: This suite is **three separate nodes** that must all be added and wired together. Don't stop after adding just one 

## 星数曲线

```mermaid
xychart-beta
    title "JasonHoku/ComfyUI-Ultimate-Auto-Sampler-Config-Grid-Testing-Suite 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-06"]
    y-axis "stars" 104 --> 109
    line [105, 106, 107, 108, 108]
```

2026-11-06 105 → 2026-12-06 108（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `2db118fee82e` · [字段定义](../../DATASET.md)*
