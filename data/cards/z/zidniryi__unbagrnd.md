# zidniryi/unbagrnd

⭐ 220 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/zidniryi/unbagrnd) · [官网](https://zidniryi.space/unbagrnd/) · 个人维护 · 中文 README

**本地离线 AI 抠图桌面应用，支持四平台与批量处理**

基于 Tauri（Rust 后端 + 前端）的桌面与 Android 应用，用本地运行的 IS-Net ONNX 模型去除图片背景，无云 API、无账户、无遥测，首次下载模型后完全离线。支持单张与批量处理（统一背景色/渐变、阴影、尺寸模板、ZIP 导出）、笔刷手动修补、边缘收缩/平滑/羽化、alpha 蒙版导出、证件照与电商尺寸预设，输出 PNG/WebP/SVG。另提供 Docker 部署的自托管 REST API 封装同一核心。模型可多选权衡速度与精度（默认约 43 MB 起，下载约 170 MB）。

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

- IS-Net 模型经 ONNX Runtime 在本地推理，首次下载后完全离线
- 批量处理：统一背景/阴影/命名模板、中途取消、失败重试、ZIP 导出
- 笔刷修补与边缘收缩/平滑/羽化等手动精修工具
- 自托管 REST API（Docker 部署、API key 管理、限流）复用同一核心

## 适用场景

- 批量给商品图换白底/证件照底色并统一尺寸导出
- 无网络环境下在本机抠图处理截图与照片
- 给自己服务器部署抠图 API 供其他程序调用
- 导出 alpha 蒙版给设计软件做图层蒙版

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L16: A small desktop app that uses AI to remove the background from images —
> L20: - **On-device AI.** Background removal runs through a real neural network
> L92: unbagrnd runs IS-Net "general use"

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `2fa3f7caef30` · [字段定义](../../DATASET.md)*
