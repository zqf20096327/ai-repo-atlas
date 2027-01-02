# ohernandezdev/pdfblood

⭐ 73 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/ohernandezdev/pdfblood) · [官网](https://pdfblood.com) · 个人维护

**面向开发者与 AI agents 的单文件 PDF 读取、编辑与生成 CLI**

单个 13 MB 二进制（无 Python/Java/浏览器依赖）的 PDF 命令行工具与 Python/TypeScript 库：从 PDF 提取表格、Markdown、文本、词框与链接；从 HTML 直接生成 PDF（打印 CSS、PDF/UA、PDF/A、Factur-X 电子发票）；支持合并、拆分、旋转、表单填写、压缩、AES-256 加密，以及 PII 识别与涂黑（HIPAA/court 规则档）。提供安装脚本、pip/brew/npm/scoop/nix 多渠道分发，含供 Claude Code/Codex 等编码 agent 使用的 agent skill 与插件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PDF 转 Markdown/表格/文本/词框/链接，读取时报告损坏与缺失内容
- 无浏览器 HTML 转 PDF，支持 PDF/UA-1、PDF/A-3b 与 Factur-X/ZUGFeRD 电子发票
- PII 列表与涂黑，重读校验后方可写出；--profile hipaa/court 规则档
- 单 13 MB 二进制；同时提供 Python、Node/Bun/Deno 与 WebAssembly 版本

## 适用场景

- 把批量 PDF 报告转成带表格的 Markdown 或 CSV 供下游处理
- 不用浏览器从 HTML 模板生成发票、报告 PDF
- 在发布或归档前查找并涂黑 PDF 中的个人信息
- 让编码 agent 安装后直接调用命令处理 PDF 任务

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L12: Agent skill
> L18: For people, pipelines and AI agents. Written in Blood, our own code, MIT.
> L26: **With your agent.** Copy this and paste it to Claude Code, Codex, Cursor or the one you use:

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `be678d34570c` · [字段定义](../../DATASET.md)*
