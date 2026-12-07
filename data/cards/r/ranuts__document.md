# ranuts/document

⭐ 2,050 · TypeScript · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/ranuts/document) · [官网](https://edit.chaxus.com/) · 个人维护

**浏览器本地编辑 Word/Excel/PPT/PDF，含实验性 AI 助手**

基于 OnlyOffice sdkjs/web-apps 的浏览器端文档工作区：在本地打开、编辑、转换并保存 Word、Excel、PowerPoint 文件，支持 PDF 注释、填表与导出 PDF，无需安装 Office 或注册账号。提供实验性 AI 助手（默认关闭），可选用设备模型或自接 AI 服务，改动需确认并可撤销；兼容 WebMCP 的浏览器 agent 可通过文档工具读写文件。支持 PWA 离线使用、Docker 自托管与 iframe 嵌入。以 AGPL-3.0 发布，文档恢复副本仅存浏览器 7 天，不构成备份。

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

- 浏览器本地编辑与格式转换：docx/xlsx/pptx 编辑，doc/odt/rtf/xls/ods/ppt/odp 兼容打开
- 实验性 AI 助手：文本撰写、表格计算、幻灯片创建、PDF 页问答，改动可审阅撤销
- WebMCP 支持：浏览器 agent 可打开、转换、导出文件并读取内容
- PWA 离线使用、Docker 自托管、iframe 嵌入 API

## 适用场景

- 不装 Office 在浏览器里编辑和转换 Office 文档
- 让 AI 起草文案、计算表格数据或生成幻灯片
- 内网/离线环境自托管一套文档编辑器
- 让浏览器 AI agent 通过工具直接处理文档文件

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L27: Open, edit, convert and save Word, Excel and PowerPoint files, and annotate PDFs in your browser. Core document pro
> L29: Use optional AI assistance (Experimental Beta), let browser agents call document tools through WebMCP, or install i
> L37: - **Work with AI (Experimental Beta).** Draft and refine text, work with spreadsheet data, create slides or ask abo

## 星数曲线

```mermaid
xychart-beta
    title "ranuts/document 星数(近 21 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 1997 --> 2054
    line [2001, 2018, 2017, 2020, 2021, 2023, 2024, 2025, 2026, 2030, 2031, 2032, 2033, 2037, 2039, 2040, 2042, 2045, 2047, 2049, 2050]
```

2026-11-07 2,001 → 2026-12-07 2,050（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `e716008f25e0` · [字段定义](../../DATASET.md)*
