# ChensirJ/FaceFusionMac

⭐ 9 · Swift · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/ChensirJ/FaceFusionMac) · 个人维护 · 中文 README

**给 Mac 用户的开箱即用本地离线换脸/换头工作台**

基于开源项目 FaceFusion 二次开发的 macOS 原生应用，用 SwiftUI + CoreML (ANE FP16) + Metal + Accelerate 构建，图片换脸、换头、视频换脸与口型同步、人脸修复、抠图与超分均离线完成。轻量版 DMG 内置 9 个 CoreML 组件，换脸无需 Python 环境；换头（FLUX.2 Klein 4B）需手动配置本地 Python 运行时并放入权重。内置本地 NSFW 拦截，不上传云端。仅支持 macOS 14+ 与 Apple Silicon。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 轻量版 DMG 内置 9 个原生 CoreML 组件，换脸无需配置 Python 环境
- 换头功能基于本地 FLUX.2 Klein 4B 4-bit 权重，需手动配置运行时
- 视频工坊支持 CoreML ANE 推理与 VideoToolbox 硬件编码并行的流水线，含 Wav2Lip 口型同步
- 内置本地离线 NSFW 安全拦截（nsfw_2 转制 CoreML FP16 模型）

## 适用场景

- 在 Mac 上离线对自拍照片做换脸与高清修复
- 替换整颗头（含发型）制作创意图片
- 对竖拍手机视频做换脸与口型同步处理

## 场景标签

`图像生成` `视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L5: > **专为 Apple Silicon 打造的纯原生 macOS 换脸 / 换头与 AI 影像工作台**，基于开源项目 FaceFusion 二次开发，采用 **SwiftUI + CoreML (ANE FP16) + Meta
> L29: > **轻量版 DMG 已内置 9 个原生 CoreML 组件**：`ArcFace`、`FaceParser`、`HyperSwap 1A 256`、`GFPGAN 1.4`、`MODNet`、`RMBG 1.4`、`RealE
> L111: - **🛡️ 内置本地离线 NSFW 安全防护**

## 星数曲线

```mermaid
xychart-beta
    title "ChensirJ/FaceFusionMac 星数(近 6 点)"
    x-axis ["2026-12-13", "2026-12-16", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-30"]
    y-axis "stars" 2 --> 10
    line [3, 4, 5, 6, 8, 9]
```

2026-12-13 3 → 2026-12-30 9（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `43f72bde5062` · [字段定义](../../DATASET.md)*
