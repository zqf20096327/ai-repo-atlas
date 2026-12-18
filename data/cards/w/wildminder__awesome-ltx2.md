# wildminder/awesome-ltx2

⭐ 608 · 推送 2026-12-14 · [GitHub](https://github.com/wildminder/awesome-ltx2) · 个人维护

**LTX-2 视频生成模型/编码器/LoRA 资源清单，面向 ComfyUI 用户**

围绕 LTX-2 视频生成套件的策展清单，收录官方与第三方模型权重、文本编码器、工具与 LoRA 资源链接。内容分为 Apps & Tools 与 Models 两个板块：前者列出桌面端整合应用、LoRA 训练节点包、低显存模型包、不可见水印标记方案与稀疏编辑权重；后者以表格列出各版本 checkpoint 的精度与体积及 HuggingFace 下载链接，涵盖 bf16、fp8、nvfp4、GGUF 等量化格式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 汇总 LTX-2/2.3/2.5 各精度量化权重（bf16/fp8/nvfp4/int8/GGUF）下载链接
- 收录低显存运行方案（最低约 6 GB VRAM 的 WanGP 模型包）
- 包含 PixelSeal/AudioSeal 不可见水印权重及启用方式说明
- 列出 LoRA 训练节点包与编辑类权重（Revelio）

## 适用场景

- 为 ComfyUI 搭建 LTX-2 视频生成工作流时查找所需权重
- 按显存条件挑选合适的量化版本模型
- 查找 LTX-2 的 LoRA 训练与视频编辑相关工具

## 场景标签

`视频生成` `精选清单` `微调` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L3: A curated list of models, text encoders, and tools for the LTX-2 video generation suite.
> L89: ## ▓ Models

## 星数曲线

```mermaid
xychart-beta
    title "wildminder/awesome-ltx2 星数(近 9 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-12-04", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 602 --> 609
    line [603, 604, 605, 606, 605, 607, 606, 608, 608]
```

2026-11-19 603 → 2026-12-18 608（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `424e3bba0119` · [字段定义](../../DATASET.md)*
