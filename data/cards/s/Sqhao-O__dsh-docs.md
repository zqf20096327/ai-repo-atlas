# Sqhao-O/dsh-docs

⭐ 15 · TypeScript · MIT · 推送 2026-11-21 · [GitHub](https://github.com/Sqhao-O/dsh-docs) · 个人维护 · 中文 README

**DeepSeek Harness 的全本地文档解析插件：读取 PDF/Office/扫描件**

以 DSH 插件形式提供本地文档解析能力：通过 `dsh plugin add dsh-doc` 安装后，agent 可调用 `dshdoc_extract` 等工具，把本地 PDF、DOCX、XLSX、PPTX、Markdown、HTML、CSV 转为 Markdown、纯文本或 JSON。Windows x64 自带哈希校验的嵌入式 Python 3.11.9 运行时与离线 Tesseract 中英文数据，支持扫描件 OCR；其他平台可用 Node Xberg 绑定作为非 OCR 回退。路径经白名单校验、仅接受字节快照，无 HTTP 服务、无 API key、无 Docker。发布包 id 为 `dsh-doc`（由 `dsh-docling` 更名）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PDF/Office/图片/扫描件转 Markdown、文本或 JSON
- Windows x64 预置离线 Python 运行时与 Tesseract 英文/简体中文 OCR 数据
- 仅读取白名单目录，路径 realpath 校验且字节快照防替换
- 仅支持本地文件，URL 输入被拒绝以避免 DNS 重绑定风险

## 适用场景

- 让 DSH agent 读取本地 PDF 报告并总结要点
- 从扫描发票图片中提取文字
- 提取本地 Excel 财务表中的表格数据

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3:  dsh-docs — local document intelligence for DeepSeek Harness: PDF, DOCX, XLSX, PPTX, Markdown, HTML, CSV, OCR, and t
> L7: **dsh-docs** gives your DeepSeek Harness agent real document intelligence —

## 星数曲线

```mermaid
xychart-beta
    title "Sqhao-O/dsh-docs 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-11-30 15 → 2026-12-29 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `938a4d82fb2e` · [字段定义](../../DATASET.md)*
