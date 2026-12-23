# PRITHIVSAKTHIUR/FLUX.2-Klein-LoRA-Studio

⭐ 24 · HTML · Apache-2.0 · 推送 2026-11-27 · [GitHub](https://github.com/PRITHIVSAKTHIUR/FLUX.2-Klein-LoRA-Studio) · [官网](https://huggingface.co/spaces/prithivMLmods/FLUX.2-Klein-LoRA-Studio) · 个人维护

**面向图像编辑需求的 FLUX.2 Klein LoRA 风格迁移平台**

基于 black-forest-labs/FLUX.2-klein-9B 模型的图像到图像编辑与风格迁移 Web 应用，集成 Klein-Consistency、Klein-Delight-Style、Best-Face-Swap、Ghost-Mannequin 等 LoRA 适配器，支持保一致性变换、光照中和、身份锁定换脸与 3D 服装体积生成。前端为带 A/B 对比滑块、历史胶片栏与拖拽上传的单页应用，后端用 FastAPI（gradio.Server）服务。需要 CUDA GPU，Python≥3.14，适配器权重首次使用时按需下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 集成多个专用 FLUX.2 Klein LoRA 适配器，按需下载与权重融合
- 双输入配置的身份保持换脸（BFS-Best-Face-Swap）
- 单页应用界面：A/B 对比滑块、历史胶片栏、快捷提示词、拖拽上传
- 支持链式编辑，可将结果作为下一轮输入

## 适用场景

- 对上传图片做风格变换、光照中和等文本引导编辑
- 用两张图进行身份锁定的人脸替换
- 本地部署图像编辑工作台并连续多轮调整结果

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: FLUX.2-Klein-LoRA-Studio is an experimental, high-performance image-to-image manipulation and style-transfer platfor
> L5: The workspace is served via a single-page web app built with a FastAPI backend server (`gradio.Server`) and a dark-m
> L100: * **Hugging Face Live Space:** https://huggingface.co/spaces/prithivMLmods/FLUX.2-Klein-LoRA-Studio

## 星数曲线

```mermaid
xychart-beta
    title "PRITHIVSAKTHIUR/FLUX.2-Klein-LoRA-Studio 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-19", "2026-12-23"]
    y-axis "stars" 22 --> 25
    line [23, 24, 24]
```

2026-11-24 23 → 2026-12-23 24（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `7e59c60256ef` · [字段定义](../../DATASET.md)*
