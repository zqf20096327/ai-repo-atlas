# KenKaiii/content-cat

⭐ 18 · TypeScript · AGPL-3.0 · 推送 2026-11-19 · [GitHub](https://github.com/KenKaiii/content-cat) · [官网](https://www.kenkais.com) · 个人维护

**面向内容创作者的图像视频生成平台，带可视化工作流编辑器**

通过 fal.ai 接口调用 Nano Banana Pro 生成 1K-4K 多比例图像，调用 Kling 2.6/2.5 Turbo 与 Wan 2.6 生成视频，支持参考图风格引导与图生视频。内置 XYFlow/Dagre 节点式工作流编辑器，可拖拽组合图像生成、视频生成、裁剪、拼接、转场、字幕等节点，工作流可保存、加载、导入导出。另提供自拍生成一致性 AI 角色、产品图摄影变体、提示词画廊与素材库。安装脚本自动装 Node.js、pnpm、PostgreSQL、Redis、Docker，需在设置中填入 fal.ai API key。AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 节点式可视化工作流编辑器（图像/视频生成、裁剪、拼接、转场、字幕）
- Kling 2.6/2.5 Turbo 与 Wan 2.6 视频生成、图生视频
- 自拍生成一致性角色与产品图多背景/灯光/角度变体
- 安装脚本自动部署 Node.js、pnpm、PostgreSQL、Redis、Docker

## 适用场景

- 用拖拽节点搭建图像/视频生成流水线
- 自拍创建一致人脸的 AI 角色内容
- 为电商产品图批量生成不同背景与角度的变体

## 场景标签

`工作流自动化` `图像生成` `视频生成` · 领域:效率与自动化

## 证据(README 行号)

> L13: - Image generation with Nano Banana Pro (1K-4K, multiple aspect ratios)
> L19: - Visual node-based editor for complex generation pipelines

## 星数曲线

```mermaid
xychart-beta
    title "KenKaiii/content-cat 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-29 18 → 2026-12-28 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `7e3ad39acac2` · [字段定义](../../DATASET.md)*
