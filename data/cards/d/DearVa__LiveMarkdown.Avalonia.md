# DearVa/LiveMarkdown.Avalonia

⭐ 190 · C# · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/DearVa/LiveMarkdown.Avalonia) · 个人维护

**面向 LLM 流式输出的 Avalonia 实时 Markdown 渲染控件库**

为 Avalonia 应用提供 Markdown 渲染控件，通过 ObservableStringBuilder 的变更事件增量更新可视化树，面向需要动态更新文本的场景，尤其是流式接收大模型输出的应用。基于 Markdig 解析，通过可选 NuGet 包扩展 LaTeX（RaTeX）、SVG 与 Mermaid 图表渲染；支持代码高亮（TextMateSharp）、表格、图片异步加载与缓存、文本搜索高亮及流式文字淡入动画。库本身不含模型调用，AI 相关性体现在其目标用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 增量式实时渲染，适配流式接收大模型输出的场景
- 可选扩展包支持 LaTeX 数学公式与 Mermaid 图表（流程图/时序图/类图等）
- 图片异步加载，支持内存/文件缓存与 HTTP 新鲜度头
- 可扩展的 Markdown 管线：注册自定义节点与生命周期钩子

## 适用场景

- 在聊天应用中实时渲染 AI 流式返回的 Markdown 回复
- 桌面应用中展示含公式、图表、代码高亮的技术文档
- 需要文本可选、可搜索的 Markdown 查看界面

## 场景标签

 · 领域:开发工具/UI 组件

## 证据(README 行号)

> L18: `LiveMarkdown.Avalonia` is a High-performance Markdown viewer for Avalonia applications.
> L19: It supports **real-time rendering** of Markdown content, so it's ideal for applications that require dynamic text
> L20: updating, **especially when streaming large model outputs**.

## 星数曲线

```mermaid
xychart-beta
    title "DearVa/LiveMarkdown.Avalonia 星数(近 8 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-23", "2026-11-28", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-11"]
    y-axis "stars" 182 --> 191
    line [183, 185, 186, 187, 188, 189, 190, 190]
```

2026-11-12 183 → 2026-12-11 190（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `27ce5d9d23bb` · [字段定义](../../DATASET.md)*
