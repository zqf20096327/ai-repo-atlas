# ranuts/document

⭐ 2,072 · TypeScript · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/ranuts/document) · [官网](https://edit.chaxus.com/) · 个人维护 · 中文 README

**浏览器本地编辑 Word/Excel/PPT/PDF，带实验性 AI 助手**

基于 OnlyOffice 编辑器（sdkjs/web-apps）改造的纯前端文档工作区：在浏览器中打开、编辑、转换并保存 .docx/.xlsx/.pptx，可标注、测量、填写并导出 PDF，文档处理在本地完成，无需账号或 Office 安装。提供实验性 AI 助手（默认关闭，可选端侧模型或自接服务）、WebMCP 工具接口供浏览器 agent 调用、PWA 离线缓存、iframe 嵌入 API 与自托管部署。恢复副本仅存于浏览器 7 天，不构成备份。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文档处理本地运行，无需上传或账号
- 实验性 AI 助手支持端侧模型与自定义 AI 服务
- WebMCP 接口让浏览器 agent 读写/转换文档
- PWA 离线缓存、iframe 嵌入与自托管静态站点

## 适用场景

- 在浏览器里直接编辑和导出 Office 文档而不安装 Office
- 让浏览器 AI agent 通过工具接口处理文档
- 内网或离线环境下自托管文档编辑器

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L27: Open, edit, convert and save Word, Excel and PowerPoint files, and annotate PDFs in your browser. Core document pro
> L37: - **Work with AI (Experimental Beta).** Draft and refine text, work with spreadsheet data, create slides or ask abo
> L38: - **Let agents handle documents.** In WebMCP-compatible browsers, AI agents can open, convert and export files, and

## 星数曲线

```mermaid
xychart-beta
    title "ranuts/document 星数(近 21 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2028 --> 2076
    line [2032, 2033, 2037, 2039, 2040, 2042, 2045, 2047, 2049, 2050, 2053, 2058, 2060, 2061, 2063, 2065, 2067, 2068, 2070, 2071, 2072]
```

2026-11-24 2,032 → 2026-12-23 2,072（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `68f80782deea` · [字段定义](../../DATASET.md)*
