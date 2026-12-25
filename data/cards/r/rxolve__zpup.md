# rxolve/zpup

⭐ 26 · HTML · MIT · 推送 2026-12-07 · [GitHub](https://github.com/rxolve/zpup) · [官网](https://rxolve.github.io/zpup/) · 个人维护

**用 JSON 描述小型 3D 场景并生成任意角度 SVG 插画的库**

TypeScript 库：将小型 3D 场景（由 dot/ellipsoid/box/cylinder/cone/pyramid 等节点组成）作为 JSON 描述，通过 renderSvg 生成无 JavaScript 的纯 SVG，自动进行遮挡排序与面向着色，支持软着色、cel 着色与轮廓线。附 MCP 服务器让 AI 模型写场景、查看图并修正；附 @zpup/motion 包输出精灵表、分层 SVG 与逐帧更新。定位为插画与游戏精灵生成，非 3D 引擎：无透视、纹理、可放置光源与文本形状。npm 安装，ESM-only，无运行时依赖，可在 Node 与浏览器运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- JSON 场景描述生成任意视角纯 SVG，单帧 5.5 KB
- 逐对形状的深度排序与自动面向着色（软/cel 着色、轮廓线）
- 提供 MCP 服务器供 Claude 等模型写入场景并自我修正
- @zpup/motion 支持 pose 插值、精灵表输出与自播放 SVG

## 适用场景

- 为图标、吉祥物、小建筑生成带体积感的插画
- 一个场景导出游戏角色各方向姿态的精灵表
- 在服务端或无 JS 环境（邮件、README）渲染图片
- 让 AI 模型通过 MCP 写场景并迭代修正绘图

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: Describe a small 3D scene as JSON and get a flat SVG picture of it from any angle. Inspired by Zdog.
> L17: **Use it from an AI model**: an MCP server lets Claude and other models write a scene, look at the picture and corr
> L39: It is not a 3D engine. There is no perspective, no textures and no light to place, and shapes that cut deep into ea

## 星数曲线

```mermaid
xychart-beta
    title "rxolve/zpup 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-25"]
    y-axis "stars" 24 --> 27
    line [25, 26, 26]
```

2026-11-26 25 → 2026-12-25 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `55534b130638` · [字段定义](../../DATASET.md)*
