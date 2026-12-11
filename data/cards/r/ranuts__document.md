# ranuts/document

⭐ 2,053 · TypeScript · AGPL-3.0 · 推送 2026-12-09 · [GitHub](https://github.com/ranuts/document) · [官网](https://edit.chaxus.com/) · 个人维护 · 中文 README

**浏览器本地编辑 Word/Excel/PPT/PDF，带实验性 AI 助手**

本地优先的浏览器文档工作区：打开、编辑、转换并保存 Word/Excel/PowerPoint，标注与导出 PDF，文档处理在本地完成，无需账号或 Office 安装。AI 助手为实验性 Beta 且默认关闭，可草拟/润色文本、处理表格数据、生成幻灯片、就 PDF 页面提问，支持端侧模型或自接 AI 服务；另提供 WebMCP 工具供浏览器 agent 调用文档操作。可作 PWA 离线使用，支持 Docker 自托管与 iframe 嵌入。基于 OnlyOffice sdkjs/web-apps 修改，采用 AGPL-3.0。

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

- 浏览器内本地编辑与转换 docx/xlsx/pptx，PDF 标注与导出
- 实验性 AI 助手支持端侧模型（演示用本地 Qwen3 4B）
- WebMCP 让浏览器 agent 打开/转换/导出文档并读取内容
- PWA 离线使用，支持 Docker 自托管与 iframe 嵌入

## 适用场景

- 不装 Office 在浏览器里编辑和导出 Office 文档
- 用 AI 草拟文档、填写表格、生成幻灯片
- 让浏览器 AI agent 批量处理本地文档
- 自托管一个离线可用的文档编辑器

## 场景标签

`AI 助手` `文档解析` · 领域:对话与助手

## 证据(README 行号)

> L27: Open, edit, convert and save Word, Excel and PowerPoint files, and annotate PDFs in your browser. Core document pro
> L29: Use optional AI assistance (Experimental Beta), let browser agents call document tools through WebMCP, or install i
> L85: **Experimental Beta.** Off by default. Answers and edits can be wrong; check important results.

## 星数曲线

```mermaid
xychart-beta
    title "ranuts/document 星数(近 19 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-11"]
    y-axis "stars" 2018 --> 2056
    line [2021, 2023, 2024, 2025, 2026, 2030, 2031, 2032, 2033, 2037, 2039, 2040, 2042, 2045, 2047, 2049, 2050, 2053, 2053]
```

2026-11-12 2,021 → 2026-12-11 2,053（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `247b43a5ac6f` · [字段定义](../../DATASET.md)*
