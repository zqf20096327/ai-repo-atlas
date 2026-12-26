# ashleykleynhans/faceswap-api

⭐ 35 · Python · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/ashleykleynhans/faceswap-api) · 个人维护

**给开发者用的 GPU 加速换脸 API：14 模型+人脸修复**

基于 FastAPI 的换脸 HTTP 服务，封装 insightface 检测与 FaceFusion 增强管线，内置 14 个 ONNX 换脸模型（inswapper/simswap/ghost/hififace 等）与 CodeFormer 人脸修复、RealESRGAN 背景放大。提供异步任务队列（串行处理以避免显存溢出）、同步接口、按性别与年龄过滤的人脸选择器、身份混合权重与边缘遮罩控制。支持 Docker 部署与源码运行，需 Python 3.12+ 与 uv，模型权重约 5.3 GB 需先下载。声明仅用于教育与研究用途。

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

- 14 个 ONNX 换脸模型，附默认分辨率与来源类型表
- CodeFormer 人脸修复与 RealESRGAN 背景放大默认启用
- VRAM-safe 串行异步任务队列，返回 job ID 轮询结果
- /docs 自动生成 Swagger API 文档

## 适用场景

- 为自己的应用提供换脸推理 HTTP 接口
- 批量提交人脸替换任务并轮询获取结果
- 在 Runpod GPU 环境部署换脸服务

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: GPU-accelerated face swapping API with 14 face swap models,
> L146: |`POST`|`/faceswap`|Submit async face swap (returns 202 with job ID)|
> L6: Powered by insightface.

## 星数曲线

```mermaid
xychart-beta
    title "ashleykleynhans/faceswap-api 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-16", "2026-12-25", "2026-12-26"]
    y-axis "stars" 32 --> 36
    line [33, 34, 35, 35]
```

2026-11-27 33 → 2026-12-26 35（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `80bdf044321e` · [字段定义](../../DATASET.md)*
