# mostafaMaghool/bidiflow

⭐ 8 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/mostafaMaghool/bidiflow) · [官网](https://bidiflow-one.vercel.app) · 个人维护

**为流式 AI 界面提供 RTL/BiDi 文本处理的前端工具库**

面向 LLM 聊天界面的 RTL（波斯语/阿拉伯语/希伯来语/乌尔都语）与双向文本工具库，解决 token 流式到达时的方向抖动、标点错位、内联代码乱序与未闭合 Markdown 代码围栏问题。机制包括：基于强文字证据锁定段落方向、用 Unicode 隔离字符（LRI/RLI/FSI/PDI）包裹内联代码/URL/数字、流式归一化器（BidiStreamNormalizer）。提供框架无关的 @bidiflow/core 与 React 组件包 @bidiflow/react，适用于 Next.js、Vite、Remix、Node.js 环境的界面。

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

- 流式归一化器在强文字证据到达后锁定段落方向，消除 ltr/rtl 中途翻转
- 用标准 Unicode 隔离字符（LRI/RLI/FSI/PDI）包裹内联代码、URL、数字
- core 包零依赖，提供 detectDirection/isolateBidiSpans 等框架无关函数
- React 包提供 BidiText、BidiMarkdown、ToolCallCard、useBidiStream 组件，采用逻辑 CSS 属性

## 适用场景

- 构建支持波斯语/阿拉伯语等 RTL 语言的 LLM 聊天界面
- 修复流式输出中混合 RTL 文本与代码时标点跳位、方向抖动的布局问题
- 在 Next.js/Vite/Remix 应用中渲染含内联代码的 RTL Markdown 消息

## 场景标签

 · 领域:前端工具库/国际化

## 证据(README 行号)

> L5: **Open-source RTL & BiDi toolkit for streaming AI interfaces.**
> L71: │   ├── core/        # Zero-dependency BiDi detector, Unicode isolator & streaming normalizer
> L76: - **Zero private app coupling:** Pure open-source primitives usable in any Next.js, Vite, Remix, or Node.js AI inte

## 星数曲线

```mermaid
xychart-beta
    title "mostafaMaghool/bidiflow 星数(近 4 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 3 --> 9
    line [4, 6, 8, 8]
```

2026-12-24 4 → 2027-01-01 8（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `789ea9e7fccf` · [字段定义](../../DATASET.md)*
