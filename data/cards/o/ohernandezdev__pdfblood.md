# ohernandezdev/pdfblood

⭐ 64 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ohernandezdev/pdfblood) · [官网](https://pdfblood.com) · 个人维护

**给个人、流水线与 AI agent 的单文件 PDF 读取/编辑/生成 CLI**

单个 12 MB 二进制的 PDF 命令行工具与 Python/TypeScript 库：从 PDF 提取 Markdown、表格（CSV/JSON）、文本、词框、链接、图片；从 HTML 无浏览器生成 PDF（含 PDF/A、PDF/UA、Factur-X 电子发票嵌入）；支持合并、拆分、旋转、表单填写、压缩、AES-256 加密及 PII 查找与涂黑（hipaa/court profile）。无 Python/Java/模型依赖，声明不上传任何数据。浏览器版可在线试用。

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

- PDF 表格转 Markdown/CSV/JSON，读取与 HTML→PDF 转换在一 Binary 内完成
- 无浏览器 HTML 生成 PDF，支持 @page、PDF/A-3b、PDF/UA-1 与 Factur-X/ZUGFeRD
- PII 检测与涂黑：--profile hipaa/court，重读校验后写入
- 提供 Python、Node/Bun/Deno 及 WebAssembly（浏览器/Cloudflare Workers）接口

## 适用场景

- 把发票/报告 PDF 转成含表格的 Markdown 或 CSV 供下游处理
- 在 CI 流水线中合并、拆分、压缩、加密 PDF
- 生成符合 PDF/A 归档要求或嵌入电子发票 XML 的 PDF
- 批量查找并涂黑文档中的个人敏感信息

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L15: **Read, edit and make PDFs: one small program instead of several packages.**
> L17: Tables and clean Markdown come out of a PDF. HTML goes in, and a PDF comes out, without a browser. Merge, split, tu
> L18: For people, pipelines and AI agents. Written in Blood, our own code, MIT.

## 星数曲线

```mermaid
xychart-beta
    title "ohernandezdev/pdfblood 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 49 --> 65
    line [50, 61, 64, 64]
```

2026-12-30 50 → 2027-01-02 64（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `14e852395ff6` · [字段定义](../../DATASET.md)*
