# NkAntony777/baiduwangpan-cli

⭐ 16 · JavaScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/NkAntony777/baiduwangpan-cli) · 个人维护 · 中文 README

**面向 AI Agent 的百度网盘命令行工具，全盘读写免下载**

Node.js 编写的百度网盘 CLI（npm 包 baiduwangpan-cli），提供全盘目录浏览、文件名/内容搜索、HTTP Range 免下载读取、PDF/ZIP/DOCX/XLSX 预览、上传下载（断点续传与 size 校验）、去重、内容整理、群聊文件浏览与直接下载等 41 条命令。核心 Agent 机制：所有命令支持 --json 结构化输出与可信退出码，`bdp serve --mcp` 可作为 MCP 服务器（stdio/HTTP）暴露 23 个带 schema 的工具。依赖 BaiduPCS-Go 引擎（安装时自动下载并做 sha256 校验）。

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

- MCP 服务器模式（stdio/HTTP），23 个带 schema 工具，Agent 可自主整理文件
- 免下载读取：HTTP Range 输出文件内容，cat/head/tail/grep/preview
- --json 结构化输出 + 退出码约定，针对 Agent 调用设计
- 本地全文索引（SQLite FTS5 + 中文二元分词）支持内容检索

## 适用场景

- 让 Claude Code/Cursor 等 Agent 直接读写和整理我的百度网盘
- 不下载整个文件就抽取网盘里 PDF 或文档的文本内容
- 浏览并直接下载网盘群聊里分享的文件
- 给网盘建立本地全文索引用中文关键词搜正文

## 场景标签

 · 领域:网盘/文件管理工具

## 证据(README 行号)

> L5: 专为 AI Agent 设计的百度网盘命令行工具
> L20: - **🔌 MCP 接入** — `bdp serve --mcp` 可作为 MCP 服务器运行（stdio 或 HTTP），工具描述与参数 schema 由客户端自动发现；23 个工具含移动/重命名/删除，Agent 可自主整理
> L26: - **🔧 双模式** — 既是 CLI 工具，也可作为 Node.js 库 `require()` 使用

## 星数曲线

```mermaid
xychart-beta
    title "NkAntony777/baiduwangpan-cli 星数(近 8 点)"
    x-axis ["2026-12-05", "2026-12-12", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-25", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 17
    line [10, 11, 12, 13, 14, 15, 16, 16]
```

2026-12-05 10 → 2027-01-02 16（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `f029b9ad2b67` · [字段定义](../../DATASET.md)*
