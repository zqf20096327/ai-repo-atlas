# MindrLabs/image-editing-qwen-image-multiple-angles

⭐ 5 · MIT · 推送 2026-12-09 · [GitHub](https://github.com/MindrLabs/image-editing-qwen-image-multiple-angles) · 组织维护 · 中文 README

**用 Qwen-Image-Edit 与多角度 LoRA 改变照片相机角度的服务**

基于 model-compose 的图像编辑服务：输入一张照片与 `<sks> 方向 俯仰 距离` 格式的文本指令，用 Qwen-Image-Edit-2511 加 fal 的 Multiple-Angles LoRA 生成新相机角度的照片，无需 3D 引导。提供 Gradio UI 与 HTTP API，指令按 8 方向 × 4 俯仰 × 3 距离组合书写。README 记录了 RTX 4090（nf4 量化）与 DGX Spark（bf16）的实测耗时与显存峰值，并给出成功率约三分之一的种子测试说明。原 bf16 权重路径需 60 GB 以上 GPU 显存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一张照片加一条方向/俯仰/距离指令即可生成新视角，无需 3D 引导
- Gradio UI 与 HTTP API 两种调用方式，LoRA 强度可经环境变量调节
- 附 166 张图像的测试记录与 RTX 4090/DGX Spark 实测耗时与显存数据
- 基础权重与 LoRA 均为 Apache-2.0

## 适用场景

- 把商品或人像照片转换到指定视角生成多角度展示图
- 本地部署图像编辑服务并通过 API 批量调用
- 在 24 GB 消费级 GPU 上以量化权重运行多视角生成实验

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: This service changes the camera angle of a photo with Qwen-Image-Edit-2511 and fal's Multiple-Angles LoRA. It takes 
> L42: The API is at http://localhost:8080/api and the Gradio UI at http://localhost:8081. It takes one source photo and a
> L66: LoRA strength is set by the server environment variable `ANGLE_LORA_WEIGHT` (default 0.9; 0 turns the LoRA off). Wi

## 星数曲线

```mermaid
xychart-beta
    title "MindrLabs/image-editing-qwen-image-multiple-angles 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-15"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-10 4 → 2026-12-15 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `c9aa4949f868` · [字段定义](../../DATASET.md)*
