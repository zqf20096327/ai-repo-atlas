# Bria-AI/bria-skill

⭐ 80 · Python · 推送 2026-12-16 · [GitHub](https://github.com/Bria-AI/bria-skill) · 组织维护

**为编程 Agent 接入 Bria AI 图像生成与编辑能力的技能集**

一组面向 Claude Code、Cursor、Cline、Codex 等 37+ 编程 Agent 的技能插件：Agent 内通过自然语言调用 Bria API 完成文生图、对象级编辑、遮罩重绘、背景移除（RMBG 2.0）、重打光/换风格/换季节、扩图、放大、产品摄影与多步流水线。包含 6 个技能，其中 vgl 技能用结构化 JSON（Visual Generation Language）定义物体、光照、构图以获得可复现输出，ad-delayer/ad-resize 处理广告素材分层与多尺寸重排。运行需注册 Bria 平台获取 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 个技能：图像生成编辑、背景移除、VGL 结构化生成、广告分层/多尺寸、Pillow 图像工具
- 对象级/遮罩级/指令级编辑，光照、风格、季节可独立控制
- VGL JSON 结构化提示实现确定性、可复现的生成结果
- 支持 Claude Code 插件市场安装及 npx 跨 Agent 安装

## 适用场景

- 在编程 Agent 里为网站生成落地页主视觉图
- 电商产品图去背景并合成到场景中
- 批量生成产品图与透明 PNG 素材
- 把成品广告拆回可编辑图层并重排多尺寸

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: Generate, edit, and precisely control images directly from your AI coding agent using Bria.ai's commercially-safe mo
> L5: **Works with:** Claude Code, Cursor, Cline, Codex, and 37+ other agents
> L46: |**bria-ai**|Controllable image generation & editing — 18+ capabilities including text-to-image, object-level editi

## 星数曲线

```mermaid
xychart-beta
    title "Bria-AI/bria-skill 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 75 --> 81
    line [76, 78, 79, 80, 80]
```

2026-11-25 76 → 2026-12-24 80（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `b7e858506529` · [字段定义](../../DATASET.md)*
