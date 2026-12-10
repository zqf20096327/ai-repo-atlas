# md2docx/md2docx

⭐ 43 · MDX · MIT · 推送 2026-12-09 · [GitHub](https://github.com/md2docx/md2docx) · [官网](https://md2docx.mayankchaudhari.com/) · 组织维护

**为开发者把 Markdown/MDAST 编译成高保真 DOCX 的转换引擎**

面向 Node.js 与浏览器的 Markdown 转 Word 引擎：将 MDAST 转换为原生 Word OpenXML 元素（表格、可编辑公式、Mermaid 图、图片栅格化），采用 Unified/MDAST 可插拔架构，官方提供 core、CLI、table、math、mermaid、image、html、react-markdown、cache 等约 17 个 npm 包组成的 monorepo。浏览器端以 Blob 零服务器生成，Node 端以 Buffer 批量生成；对失败图表提供降级回退与语法自修复。MIT 许可。README 提到其动机之一是生成式 AI 工具产出的 Markdown 输出需要转成文档。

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

- Markdown 直接转换为原生 Word OpenXML 元素（docx.Table、docx.Math 等）
- Unified/MDAST 可插拔架构，官方 @m2d/* 插件套件+自定义插件
- 同构运行时：浏览器 Blob 客户端生成与 Node.js Buffer 批量生成
- 提供约 17 个 npm 包的 monorepo（含 CLI 与 React 渲染器）

## 适用场景

- 把生成式 AI 工具输出的 Markdown 转成格式化的 Word 文档
- 在浏览器端零服务器地导出 DOCX 文件
- Node 服务端批量将 Markdown 内容生成为可编辑报告

## 场景标签

 · 领域:开发者工具/文档处理

## 证据(README 行号)

> L28: > **Md2Docx**: A powerful, pluggable, and extensible Markdown to Microsoft Word (`.docx`) document engine for Node.
> L32: Modern applications, technical platforms, and **Generative AI** tools produce structured output in **Markdown**. `M

## 星数曲线

```mermaid
xychart-beta
    title "md2docx/md2docx 星数(近 3 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-12-10"]
    y-axis "stars" 40 --> 44
    line [41, 43, 43]
```

2026-11-11 41 → 2026-12-10 43（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `a4b652ebf6e1` · [字段定义](../../DATASET.md)*
