# kyh/ai-canvas

⭐ 41 · TypeScript · 推送 2026-12-14 · [GitHub](https://github.com/kyh/ai-canvas) · [官网](https://canvas.kyh.io) · 个人维护

**可 fork 的 Next.js 模板：用自然语言在无限画布上生成和编辑设计**

基于 Next.js + Konva 的 AI 设计画布模板，提供缩放、平移、多选的无限画布编辑器，支持文本、框架和图像块及图层管理。AI 侧通过 eve agent 框架与 Vercel AI Gateway 接入模型，生成文本、框架、AI 图像（gpt-image-1）及可交互 HTML 块；每轮请求附带画布 PNG 快照与结构化 JSON 上下文实现视觉感知。访客以 BYO-key 方式提供自己的网关密钥，按会话运行。面向想自建 Canva/Figma 类设计工具的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言在无限画布上生成/编辑文本、框架、图像与 HTML 块
- 每轮请求附带画布 PNG 快照与结构化 JSON 上下文
- BYO-key：访客自带 Vercel AI Gateway 密钥，按会话运行
- 图层级 inspector 建议操作，支持逐步撤销

## 适用场景

- 自建 Canva/Figma 类在线设计工具
- 搭建原型设计应用与图表编辑器
- 构建演示文稿制作或白板应用

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L7: Forkable Next.js template featuring an AI design canvas — generate, edit, and compose on an infinite canvas in natur
> L29: - Generation tools include generate text, frames, and AI images (gpt-image-1), or build/update live interactive HTM

## 星数曲线

```mermaid
xychart-beta
    title "kyh/ai-canvas 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-13", "2026-12-16", "2026-12-24"]
    y-axis "stars" 39 --> 42
    line [40, 41, 40, 41, 41]
```

2026-11-25 40 → 2026-12-24 41（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `fd6781c5d79b` · [字段定义](../../DATASET.md)*
