# JasonHoku/ComfyUI-Ultimate-Auto-Sampler-Config-Grid-Testing-Suite

⭐ 109 · Python · 推送 2026-12-06 · [GitHub](https://github.com/JasonHoku/ComfyUI-Ultimate-Auto-Sampler-Config-Grid-Testing-Suite) · 个人维护

**ComfyUI 采样参数网格测试套件：一次跑完批量对比**

由三个 ComfyUI 自定义节点组成的测试套件：Config Builder 构建配置、Sampler Grid 按笛卡尔积生成 sampler/scheduler/CFG/prompt/LoRA/模型等参数组合的图片网格、Grid Dashboard 以无限画布交互查看结果。支持多 checkpoint、LoRA 堆叠、CLIP skip、种子策略、智能缓存与断点续跑，可将任务分发到多个 ComfyUI 实例并行处理。面向使用 ComfyUI 做图像生成并需要系统化对比参数的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 笛卡尔积引擎一次生成全部参数组合的图片网格
- 无限画布仪表盘支持虚拟滚动浏览数千张图
- 多机分布式处理与模型自动同步到 worker
- 从 CivitAI API 按 SHA256 自动获取 LoRA 触发词并本地缓存

## 适用场景

- 对比不同 sampler/scheduler/CFG 找到合适出图参数
- 批量测试多个 checkpoint 与 LoRA 组合效果
- 用多台机器分担大规模网格生成任务
- 评估不同 seed 下生成结果的一致性

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L9: **A professional-grade benchmarking and "IDE-like" testing suite for ComfyUI.**
> L11: Stop guessing which Sampler, Scheduler, Prompt, Denoise, Model, Lora or CFG value works best. This custom node suit
> L31: |2|**Ultimate Sampler Grid**|The generator — **required**|

## 星数曲线

```mermaid
xychart-beta
    title "JasonHoku/ComfyUI-Ultimate-Auto-Sampler-Config-Grid-Testing-Suite 星数(近 6 点)"
    x-axis ["2026-11-13", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-12"]
    y-axis "stars" 104 --> 110
    line [105, 106, 107, 108, 109, 109]
```

2026-11-13 105 → 2026-12-12 109（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 low · 依据 README sha `eea863801a45` · [字段定义](../../DATASET.md)*
