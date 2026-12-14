# ranuts/document

⭐ 2,060 · TypeScript · AGPL-3.0 · 推送 2026-12-13 · [GitHub](https://github.com/ranuts/document) · [官网](https://edit.chaxus.com/) · 个人维护 · 中文 README

**浏览器本地编辑 Office 文档与 PDF 的编辑器，带可选 AI 助手**

在浏览器中打开、编辑、转换并保存 Word/Excel/PowerPoint 文件并注释 PDF，核心文档处理在本地运行，无需账号或 Office 安装。提供实验性 AI 助手（默认关闭）用于起草文本、处理表格数据、生成幻灯片及询问 PDF 内容，并支持 WebMCP 让浏览器 agent 调用文档工具。可安装为 PWA 离线使用，也可自托管或通过 iframe API 嵌入应用。基于 OnlyOffice 编辑器的修改版本，AGPL-3.0 许可。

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

- docx/xlsx/pptx 本地编辑与 PDF 注释，可导出 PDF
- 实验性 AI 助手支持本机模型或自选 AI 服务，应用前可审查与撤销
- WebMCP 使浏览器 agent 能打开、转换、导出文件并读取内容
- Docker 一行命令自托管，或通过 iframe API 嵌入

## 适用场景

- 不安装 Office 在浏览器里编辑和转换文档
- 离线环境下作为 PWA 处理本地文档
- 让浏览器 AI agent 批量处理文档读取与导出
- 把文档编辑能力嵌入自己的应用

## 场景标签

 · 领域:办公/文档工具

## 证据(README 行号)

> L27: Open, edit, convert and save Word, Excel and PowerPoint files, and annotate PDFs in your browser. Core document pro
> L29: Use optional AI assistance (Experimental Beta), let browser agents call document tools through WebMCP, or install i
> L85: **Experimental Beta.** Off by default. Answers and edits can be wrong; check important results.

## 星数曲线

```mermaid
xychart-beta
    title "ranuts/document 星数(近 20 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 2020 --> 2063
    line [2023, 2024, 2025, 2026, 2030, 2031, 2032, 2033, 2037, 2039, 2040, 2042, 2045, 2047, 2049, 2050, 2053, 2058, 2060, 2060]
```

2026-11-15 2,023 → 2026-12-14 2,060（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `68572b4f8206` · [字段定义](../../DATASET.md)*
