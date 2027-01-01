# ZenAlexa/glass-ripple

⭐ 14 · TypeScript · MIT · 推送 2026-07-28 · [GitHub](https://github.com/ZenAlexa/glass-ripple) · [官网](https://zenalexa.github.io/glass-ripple/) · 个人维护

**面向 AI 产品落地页的 GPU 波纹 Hero 视觉效果库**

一个 TypeScript/Three.js 前端组件库：在单个 canvas 上运行实时水波模拟、折射、半调纹理与 CRT 显示处理，共 11 个 GPU pass。面向为 AI 产品制作落地页/hero 区块的前端开发者，内置 186 个带来源与许可元数据的品牌图标预设，提供运行时 API（setIcon/setWave/setTint/dispose）与完整 TypeScript 声明。运行要求浏览器支持 WebGL2、Intl.Segmenter 与 ES modules；唯一必需 peer 依赖为 Three.js。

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

- 11 个 GPU pass 的 WebGL2 着色器管线（波模拟/法线/模糊/折射/半调/色差/CRT/vignette）
- 186 个带来源、包版本与许可元数据的品牌图标预设，分 9 类
- 运行时 API：图标切换（crossfade/immediate）、波形与色调调整、资源释放
- 支持单路径与完整 SVG 的自定义图标输入

## 适用场景

- 为 AI 产品官网 hero 区块添加带 CRT 质感的交互波纹效果
- 按品牌图标展示 AI 模型/工具目录页面
- 需要键盘可达与 reduced-motion 降级路径的可访问性落地页

## 场景标签

 · 领域:前端开发/视觉特效

## 证据(README 行号)

> L3: **A reactive WebGL2 hero surface for AI products.**
> L5: Glass Ripple combines a real-time wave simulation, refraction, halftone texture, and a CRT display treatment in one 
> L201: Glass Ripple requires WebGL2, `Intl.Segmenter`, modern SVG image decoding, and ES modules. The browser suite cover

## 星数曲线

```mermaid
xychart-beta
    title "ZenAlexa/glass-ripple 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-28", "2027-01-01"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-25 13 → 2027-01-01 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b725f25f2355` · [字段定义](../../DATASET.md)*
