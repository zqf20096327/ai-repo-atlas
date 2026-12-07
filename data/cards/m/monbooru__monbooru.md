# monbooru/monbooru

⭐ 170 · Go · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/monbooru/monbooru) · [官网](https://monbooru.github.io/demo/) · 个人维护

**个人媒体库的自托管 Danbooru 风格标签画廊**

自托管的单机图库应用：以 Danbooru 风格的标签体系管理本地图片、视频、GIF 与漫画压缩包，支持文件监视、SHA-256 去重、标签管理（合并/别名/implication/来源追踪）、复杂搜索语法与批量操作。可选本地 ONNX 模型自动打标（WD14、PixAI 等，CPU 或 GPU）；联网功能由可选伴侣程序 monloader/monworker 承担。主体为单个 Go 二进制，每库一个 SQLite 文件，通过浏览器访问 localhost:8455。README 明确不建议直接暴露公网。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 ONNX 模型自动打标（WD14、JoyTag、PixAI 等，可多模型并行，支持视频与压缩包）
- 标签来源追踪（provenance）：可按来源查看、映射与移除标签
- SHA-256 去重与近似重复检测及并排清理工具
- 读取 A1111/Forge 与 ComfyUI 的生成元数据（提示词、模型、种子、完整工作流）

## 适用场景

- 本地收藏的图片/漫画用标签体系组织并快速检索
- 用本地模型为动漫图片批量自动打标
- 管理 AI 生成图并保留完整的生成参数
- 在局域网内多设备（含手机）浏览个人图库

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L3: Your own private, lightweight and fast booru: a Danbooru-style tag-based gallery for your local media.
> L28: - **Auto-tagging** with ONNX models (WD14 SwinV2, animetimm EVA02, JoyTag, Camie v2, PixAI, or any compatible model
> L6: Monbooru is fully functional as a standalone application. The app itself never touches the internet; online features

## 星数曲线

```mermaid
xychart-beta
    title "monbooru/monbooru 星数(近 25 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 107 --> 175
    line [112, 138, 141, 143, 145, 146, 147, 149, 150, 151, 153, 154, 153, 155, 156, 158, 159, 160, 161, 163, 164, 166, 168, 170, 170]
```

2026-11-07 112 → 2026-12-07 170（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `b552039505dd` · [字段定义](../../DATASET.md)*
