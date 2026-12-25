# arifszn/seemore

⭐ 23 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/arifszn/seemore) · [官网](https://arifszn.github.io/seemore) · 个人维护

**面向 AI 生成 Markdown 文件夹的零配置文档站点渲染工具**

seemore 将任意已有的 Markdown/MDX 文件夹原地渲染为站点，无需脚手架、配置文件或构建改动。支持实时预览、浏览器内双击编辑并写回文件、静态构建导出 dist/、单密码加密保护、无服务全文搜索、Mermaid/D2 图表、wikilinks、12 主题。提供 CLI（npx seemore）、macOS/Windows/Linux 桌面应用、VS Code/Cursor 扩展和 agent skill 四种形态。要求 Node.js 22+；不支持版本化文档与翻译，布局不可替换为自定义 React 组件。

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

- 零配置：对已有文件夹直接渲染，不移动文件、不改代码
- 实时预览 + 浏览器内联编辑并写回磁盘
- seemore build 静态导出，支持密码加密站点
- CLI、桌面应用、编辑器扩展、agent skill 四种使用形态

## 适用场景

- 为 AI 工具生成的 README/规范/笔记文件夹快速生成文档站点
- 本地浏览研究笔记或知识库，无需迁移文件
- 静态托管到 Netlify/Cloudflare Pages/GitHub Pages 并加密码保护
- 在编辑器中边写 Markdown 边看渲染效果

## 场景标签

 · 领域:开发者工具/文档生成

## 证据(README 行号)

> L25: **seemore** points at that folder and renders it as a real site. Other docs frameworks need a project first: a scaf
> L38: npx seemore   # renders this folder at http://localhost:4040

## 星数曲线

```mermaid
xychart-beta
    title "arifszn/seemore 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-20", "2026-12-25"]
    y-axis "stars" 21 --> 24
    line [22, 23, 23]
```

2026-11-26 22 → 2026-12-25 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `88b16613c400` · [字段定义](../../DATASET.md)*
