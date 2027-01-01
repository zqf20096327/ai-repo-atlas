# zidniryi/unbagrnd

⭐ 224 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/zidniryi/unbagrnd) · [官网](https://zidniryi.space/unbagrnd/) · 个人维护 · 中文 README

**本地运行的 AI 抠图与放大桌面应用，多平台离线使用**

基于 Tauri + Rust 的桌面/移动应用，通过 ONNX Runtime 在本地运行 IS-Net 等 background-removal 模型生成抠图，附 Real-ESRGAN 2×/4× 放大；支持批量处理、笔刷修复、边缘羽化、背景填充、证件照/电商尺寸预设、alpha 遮罩导出。MIT 许可，无云 API 与账号；模型首次使用时一次性下载后完全离线。BEN2/BEN3 模型需要约 2.3–3.4 GB 内存。另提供自托管的 REST API 封装同一推理核心，Docker 部署。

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

- IS-Net/BEN2/BEN3 多模型可选，ONNX Runtime 本地推理，模型缓存后离线使用
- Real-ESRGAN 2×/4× 放大，模型内置应用内
- 批量处理支持统一背景/阴影/命名模板/ZIP 导出
- 自托管 REST API 复用同一推理核心，docker compose 一键启动

## 适用场景

- 批量给电商产品图换背景并输出平台尺寸
- 离线环境下给证件照换红/蓝底
- 把抠出的 alpha 遮罩导入设计工具做图层蒙版
- 自建服务器批量提供抠图 API

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L16: A small desktop app that uses AI to remove the background from images —
> L103: unbagrnd runs IS-Net "general use"
> L262: A self-hosted REST API wrapping the exact same on-device background-removal

## 星数曲线

```mermaid
xychart-beta
    title "zidniryi/unbagrnd 星数(近 18 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 208 --> 225
    line [209, 213, 215, 217, 218, 217, 218, 219, 220, 219, 218, 219, 220, 219, 220, 221, 223, 224]
```

2026-12-03 209 → 2027-01-01 224（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `45ebd9dcfbb2` · [字段定义](../../DATASET.md)*
