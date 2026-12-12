# wink-wink-wink555/MarkiNote

⭐ 106 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/wink-wink-wink555/MarkiNote) · 个人维护 · 中文 README

**自托管 Markdown 工作区：AI Agent 代管文档读写与检索**

把本地 Markdown 目录变成浏览器端的写作、阅读与 AI 辅助知识工作区。技术栈为 React 19/TypeScript 客户端、FastAPI 单体后端、NGINX 同源网关，Docker Compose 部署，可选 PostgreSQL、Prometheus、OpenTelemetry 配置。AI Agent 提供 11 个受控工具：读文件、列目录、全文搜索、创建/编辑/移动/删除文档、网页搜索与抓取，写操作需 opt-in 授权、逐资源选择、一次性审批并记录操作日志，支持单次操作回滚。当前为 Beta，面向单机自托管评估，不含多用户账户体系。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- AI Agent 提供 11 个工具，覆盖文档读写、搜索与网页抓取
- 写操作由 opt-in 授权、一次性审批、操作日志与单次回滚保障
- Markdown 渲染支持 Mermaid、KaTeX，UI 支持中英法日四语
- 提供 before-image 备份卷与可恢复删除的回收站

## 适用场景

- 自托管管理个人 Markdown 笔记库
- 让 AI 按自然语言整理、移动、批量修改文档
- 在写作时以当前文档为上下文进行 AI 对话辅助

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L15: MarkiNote turns a directory of Markdown files into a browser-based writing, reading, and AI-assisted knowledge work
> L17: The AI assistant is an agent rather than a chat-only sidebar: it can inspect the library, search content, create an
> L33: |AI|DeepSeek and Kimi allowlists, streaming SSE, 11 bounded tools|

## 星数曲线

```mermaid
xychart-beta
    title "wink-wink-wink555/MarkiNote 星数(近 4 点)"
    x-axis ["2026-11-13", "2026-12-05", "2026-12-10", "2026-12-12"]
    y-axis "stars" 105 --> 108
    line [106, 107, 106, 106]
```

2026-11-13 106 → 2026-12-12 106（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `e3e0052f5891` · [字段定义](../../DATASET.md)*
