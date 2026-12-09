# Alqudimi/PhotoRevive

⭐ 18 · TypeScript · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/Alqudimi/PhotoRevive) · 组织维护

**面向个人与专业用户的老照片修复上色平台**

由 Alqudimi Technology 提供的照片修复 Web 平台，将四个图像修复模型编排为统一流水线：InstructIR 按自然语言指令预处理、OpenCV 算法检测划痕并修复、DDColor 自动上色、CodeFormer 面部增强、SwinIR 2x-4x 超分辨率。后端为 FastAPI 处理引擎加 Express API 层，模型经 Replicate API 在云端 GPU 执行，AI 模型不可用时回退到 OpenCV 算法。限制：依赖 Replicate API key，处理耗时 3-120 秒/图，上传上限 10MB，按图产生 API 调用费用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四模型流水线：指令理解→损伤修复→上色→面部增强→超分辨率
- 自然语言指令控制修复目标（InstructIR）
- AI 不可用时自动回退到 OpenCV 算法（Telea 修复、CLAHE 等）
- 图像经 API 处理后不永久存储，自动清理

## 适用场景

- 修复和上色家庭老照片并制作数字档案
- 博物馆与档案馆的历史照片数字化
- 摄影工作室与出版媒体的照片增强服务

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5: **Alqudimi Technology** is an advanced photo restoration platform that combines state-of-the-art artificial intellig
> L131: - **Replicate API Integration**: Professional GPU infrastructure for model execution
> L135: All AI models run on professional GPU infrastructure via Replicate API:

## 星数曲线

```mermaid
xychart-beta
    title "Alqudimi/PhotoRevive 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-09"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-04 18 → 2026-12-09 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `6a815ca34a1a` · [字段定义](../../DATASET.md)*
