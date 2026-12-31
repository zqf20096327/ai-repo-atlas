# TakashiYoshinaga/LocalVisionAI-for-Unity

⭐ 20 · C# · MIT · 推送 2026-12-27 · [GitHub](https://github.com/TakashiYoshinaga/LocalVisionAI-for-Unity) · [官网](https://takashiyoshinaga.github.io/portfolio/) · 个人维护

**Android 离线 Unity 示例：端上用 Gemma 描述相机画面并回答问题**

基于 Unity 的完整离线示例项目，用 Google 的 LiteRT-LM 在 Android 设备端运行 Gemma 4 E2B 模型（约 2.6 GB，需单独下载后放入项目），实现相机图像描述、定向文本与数字提取、纯文本问答；图像与提示词不离开设备。提供 AR Foundation、WebCamTexture、Android XR、Meta Quest 3 四个示例工程，构建时模型自动切分为 1 GiB 并入 APK，支持 macOS/Windows 编辑器直接推理。仅支持 Android ARM64（API 29+）构建，答案不流式返回。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型打包进 APK，推理全程离线，图像与提示词不出设备
- 四个示例工程覆盖 ARCore、WebCamTexture、Android XR、Meta Quest 3
- 支持 thinking 开关、Top K/Top P/Temperature/Seed 等推理参数配置
- macOS/Windows 编辑器可直接加载模型推理（Metal/Direct3D 12，CPU 回退）

## 适用场景

- 在无网络环境下让设备描述相机画面并回答提问
- AR 应用中用自然语言替代固定 ROI 做文字与数字提取
- 为 Meta Quest 或 Android XR 设备开发离线视觉问答功能

## 场景标签

`多模态` · 领域:感知与多模态

## 证据(README 行号)

> L5: A **fully offline** Unity sample that analyzes Android camera images with Gemma. It uses Google's LiteRT-LM, with th
> L17: |Main features|Camera-image description, targeted text and number extraction, text-only Q&A|
> L21: |Model|Gemma 4 E2B (about 2.6 GB, downloaded separately)|

## 星数曲线

```mermaid
xychart-beta
    title "TakashiYoshinaga/LocalVisionAI-for-Unity 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-14", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 12 --> 21
    line [13, 14, 15, 17, 20, 20]
```

2026-12-02 13 → 2026-12-31 20（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `fb58b05dc645` · [字段定义](../../DATASET.md)*
