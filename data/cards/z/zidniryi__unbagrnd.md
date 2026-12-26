# zidniryi/unbagrnd

⭐ 220 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/zidniryi/unbagrnd) · [官网](https://zidniryi.space/unbagrnd/) · 个人维护

**跨平台离线 AI 抠图与放大桌面应用，含自托管 API**

基于 Tauri（Rust 后端）的图像背景移除与放大应用，覆盖 macOS/Windows/Linux/Android。抠图通过 ONNX Runtime 在本地运行 IS-Net 模型，支持多模型切换、批量处理、笔刷修边、AI 放大（Real-ESRGAN）、抠图导出与证件照/电商尺寸预设。另提供 docker compose 部署的自托管 REST API，复用同一推理核心。安装器从 Releases 页下载，模型首次使用时下载后离线运行；Android 版含 AdMob 广告。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ONNX Runtime 本地推理 IS-Net 模型，多模型可选并本地缓存
- Real-ESRGAN 2×/4× 放大，模型内置应用内
- 批量处理、边缘羽化/平滑、alpha 蒙版导出、多种尺寸预设
- 自托管 REST API 与桌面端共用同一 Rust 推理核心

## 适用场景

- 无网络环境下本地批量去除图片背景
- 为商品图批量生成统一底色/阴影/尺寸的输出
- 自托管 API 在自己服务器上提供抠图服务
- 导出 alpha 蒙版供设计工具做图层蒙版

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L16: A small desktop app that uses AI to remove the background from images —
> L99: unbagrnd runs IS-Net "general use"
> L101: Segmentation"*, ECCV 2022) as an ONNX model, via the `ort`

## 星数曲线

```mermaid
xychart-beta
    title "zidniryi/unbagrnd 星数(近 21 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 198 --> 222
    line [200, 202, 204, 205, 206, 209, 213, 215, 217, 218, 217, 218, 219, 220, 219, 218, 219, 220, 219, 220, 220]
```

2026-11-27 200 → 2026-12-26 220（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `5f7a47aa49eb` · [字段定义](../../DATASET.md)*
