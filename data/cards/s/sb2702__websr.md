# sb2702/websr

⭐ 199 · Jupyter Notebook · MIT · 推送 2026-12-18 · [GitHub](https://github.com/sb2702/websr) · [官网](https://websr.dev) · 个人维护

**在浏览器中实时超分辨率/放大视频与图像的 JS 库**

开源 JavaScript 库/SDK，通过 WebGPU 计算着色器在浏览器端对视频与图像运行实时 AI 超分辨率放大。内置 XS 到 L 多档网络规模及 Real-ESRGAN x4v3 蒸馏 UNet，提供动画/实拍/3D 预训练权重；支持大图自动分块以适配显存、运行时切换网络、OffscreenCanvas 工作线程处理，另有 WebGL2 后端作为无 WebGPU 时的回退。权重文件置于仓库内通过 CDN 加载，README 声明项目尚在早期开发、API 可能变动、不建议用于生产。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- WebGPU 计算着色器实现实时视频/图像超分，附 WebGL2 回退后端
- XS–L 多档网络与 Real-ESRGAN 蒸馏 UNet，含动画/实拍/3D 预训练权重
- 大图自动分块适配显存，支持 f16 计算与运行时切换网络
- OffscreenCanvas 支持工作线程处理，可选每视频校准

## 适用场景

- 在网页中对视频播放做实时放大增强
- 对上传的图像在客户端本地超分辨率处理
- 根据内容类型（动画/实拍）自动选择放大模型

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: A free and open-source Javascript library / SDK for running practical, real-time AI Upscaling of videos and images o
> L14: - ✅ Real-time AI upscaling using WebGPU compute shaders

## 星数曲线

```mermaid
xychart-beta
    title "sb2702/websr 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-26", "2026-12-02", "2026-12-07", "2026-12-15", "2026-12-18", "2026-12-19"]
    y-axis "stars" 194 --> 200
    line [195, 196, 197, 198, 199, 198, 199, 199]
```

2026-11-20 195 → 2026-12-19 199（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c48cc89c2335` · [字段定义](../../DATASET.md)*
