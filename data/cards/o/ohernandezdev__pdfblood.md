# ohernandezdev/pdfblood

⭐ 64 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ohernandezdev/pdfblood) · [官网](https://pdfblood.com) · 个人维护

**给开发者与 AI agent 的单二进制 PDF 读取、编辑、生成 CLI**

以 Blood 语言编写的单一 7.8 MB 二进制 CLI，同时提供 Python 与 TypeScript/JavaScript 绑定及 WebAssembly 版本。读取侧输出 Markdown、表格（CSV/JSON）、逐页文本、文字坐标、链接与图片；生成侧从 HTML/CSS 生成 PDF，不依赖浏览器；编辑侧支持合并、拆分、重排、旋转、表单填写与图片导出。面向人、流水线与 AI agent（提供 agent skill 提示词模板）。无 OCR，不支持改写页内文字，表单不支持 XFA，文件上限 1 GiB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- PDF 转 Markdown/表格/文本/链接/图片的读取子命令集，多数输出 JSON
- 从 HTML+CSS 生成 PDF，不依赖浏览器或网络，支持 @page 分页与 PDF/UA 无障碍输出
- 合并、拆分、重排、旋转、表单填写（JSON 输入）、图片导出等编辑操作
- 提供 Python、Node/Bun/Deno 绑定与浏览器/Cloudflare Workers 的 WebAssembly 版本

## 适用场景

- 把业务报表 PDF 中的表格提取为 CSV 供流水线处理
- 让 AI agent 读取 PDF 并获取限定大小的 Markdown 上下文
- 不启浏览器的情况下把 HTML 发票渲染为 PDF
- 批量合并、拆分 PDF 或按 JSON 填写表单

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L15: **Read, edit and make PDFs: one small program instead of several packages.**
> L18: For people, pipelines and AI agents. Written in Blood, our own code, MIT.
> L26: **With your agent.** Copy this and paste it to Claude Code, Codex, Cursor or the one you use:

## 星数曲线

```mermaid
xychart-beta
    title "ohernandezdev/pdfblood 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 49 --> 65
    line [50, 61, 64]
```

2026-12-30 50 → 2027-01-01 64（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `c7c23a9c7e80` · [字段定义](../../DATASET.md)*
