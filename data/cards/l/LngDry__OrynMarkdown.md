# LngDry/OrynMarkdown

⭐ 3 · Swift · MIT · 推送 2026-12-25 · [GitHub](https://github.com/LngDry/OrynMarkdown) · 个人维护

**SwiftUI 流式 Markdown/LaTeX 渲染库，为 LLM 聊天界面服务**

面向 LLM 聊天场景的 SwiftUI Markdown 与 LaTeX 渲染组件：输入流式到达的部分文本，只做增量绘制——已完成文字不重排，未闭合的公式/强调/链接等待完整后再排版显示，末帧与完整文本渲染结果一致。公式排版由内置 SwiftMath 承担，支持 GFM 表格、19 种语言代码高亮、自定义内容块注册；不落盘、不发起网络请求。要求 iOS 26.5+ 与 Swift 6.2 工具链，API 尚在 1.0 前变动期，不支持图片、原始 HTML 与脚注。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 增量渲染契约：已绘制内容不回流，末帧等价于完整文本渲染
- 公式完整后一次排版，未闭合定界符不闪烁原始语法
- 模型输出常见笔误预处理（定界符错位、公式内 CJK、\boxed）
- 自定义 fence 语言注册为应用自绘内容块（图表/卡片）

## 适用场景

- 在 iOS LLM 聊天应用中流式渲染模型回答
- 渲染含数学公式的模型输出而不闪现 LaTeX 源码
- 按语言注册自绘内容块（投票/图表卡片）嵌入回答流

## 场景标签

 · 领域:移动开发/UI 组件库

## 证据(README 行号)

> L6: A SwiftUI Markdown renderer for answers that are still being written. Feed it
> L13: It was built for, and is used in, the Oryn app.
> L207: OrynMarkdown draws the answers in Oryn, an iPhone app for chatting with

## 星数曲线

```mermaid
xychart-beta
    title "LngDry/OrynMarkdown 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-25 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `1224c14d11b1` · [字段定义](../../DATASET.md)*
