# ashleykleynhans/faceswap-api

⭐ 35 · Python · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/ashleykleynhans/faceswap-api) · 个人维护

**GPU 加速的人脸互换 API：14 个模型+面部修复**

基于 FastAPI 的人脸互换 HTTP 服务，聚合 14 个 ONNX 换脸模型（inswapper、simswap、ghost、hyperswap 等），默认启用 CodeFormer 面部修复与 RealESRGAN 背景放大，支持按性别/年龄筛选人脸、身份混合权重与掩码边缘控制。通过 VRAM 安全的串行异步队列处理请求，提供同步/异步端点与自动生成的 Swagger 文档。代码构建于 FaceFusion、inswapper 与 CodeFormer 之上。README 声明仅用于教育与研究目的，模型文件需自行下载（约 5.3 GB）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 14 个可切换的换脸 ONNX 模型
- CodeFormer 面部修复 + RealESRGAN 背景放大（默认开启）
- VRAM 安全串行队列，逐个处理请求
- 同步/异步双端点，自动生成 Swagger API 文档

## 适用场景

- 自建 HTTP 服务批量执行图片人脸互换
- 在 Runpod 等 GPU 环境部署换脸 API
- 对换脸结果做人脸修复与背景超分

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: GPU-accelerated face swapping API with 14 face swap models,
> L18: - **14 face swap models**: inswapper, simswap, ghost, hififace, hyperswap, blendswap, uniface, alphaface
> L146: |`POST`|`/faceswap`|Submit async face swap (returns 202 with job ID)|

## 星数曲线

```mermaid
xychart-beta
    title "ashleykleynhans/faceswap-api 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-16", "2026-12-25", "2027-01-02"]
    y-axis "stars" 32 --> 36
    line [33, 34, 35, 35]
```

2026-12-03 33 → 2027-01-02 35（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `0614e831544a` · [字段定义](../../DATASET.md)*
