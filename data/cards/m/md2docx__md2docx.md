# md2docx/md2docx

⭐ 44 · MDX · MIT · 推送 2026-12-20 · [GitHub](https://github.com/md2docx/md2docx) · [官网](https://md2docx.js.org/) · 个人维护

**面向 Node.js 与浏览器的 Markdown/MDAST 转 DOCX 转换引擎**

将 Markdown 抽象语法树（MDAST）编译为原生 Word OpenXML 元素（表格、公式、图片、大纲编号）的文档转换引擎，可在浏览器端生成 Blob 或在 Node.js 端批量生成 Buffer。采用 Unified/MDAST 插件架构，提供 all-in-one 包、core 引擎、CLI 及表格/列表/公式/Mermaid/图片/HTML/React 等 20 余个官方 @m2d/* 插件，支持失败图表降级与语法自动修复。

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

- Markdown 转换为原生 Word OpenXML 元素（docx.Table、docx.Math、docx.ImageRun）
- 插件化 Unified/MDAST 架构，可用官方插件或自写插件扩展
- 浏览器零服务端生成（Blob）与 Node.js 高吞吐批量生成（Buffer）双运行时
- 提供 CLI 工具与 20 余个 monorepo 官方插件包

## 适用场景

- 把应用生成的 Markdown 内容导出为可编辑的 Word 文档
- 为生成式 AI 工具输出的 Markdown 结果生成高保真 DOCX 报告
- 在服务端批量将 Markdown 文档转换为 DOCX

## 场景标签

 · 领域:文档处理/转换工具

## 证据(README 行号)

> L32: Modern applications, technical platforms, and **Generative AI** tools produce structured output in **Markdown**. `M
> L35: - 🧩 **Pluggable Core & Rich Plugin Suite**: Fully extensible Unified/MDAST architecture. Use the all-in-one package

## 星数曲线

```mermaid
xychart-beta
    title "md2docx/md2docx 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-20", "2026-12-23"]
    y-axis "stars" 42 --> 45
    line [43, 44, 44]
```

2026-11-24 43 → 2026-12-23 44（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `284832a10adb` · [字段定义](../../DATASET.md)*
