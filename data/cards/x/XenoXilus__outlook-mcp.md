# XenoXilus/outlook-mcp

⭐ 33 · JavaScript · 推送 2026-11-03 · [GitHub](https://github.com/XenoXilus/outlook-mcp) · 个人维护

**让 AI 助手经 MCP 操作 Outlook 邮件、日历与 SharePoint**

基于 Microsoft Graph API 的 MCP 服务器，向 Claude Desktop、Claude Code 等客户端暴露邮件读写/搜索/回复、日历管理、SharePoint 文件访问、Office 文档解析与发票收据收集等工具。安装提供 Claude Desktop 的 DXT 扩展（预构建下载或源码打包）与 CLI 配置两种方式，运行需 Node.js，并要求用户先在 Azure 注册应用获取 Client ID/Tenant ID（PKCE 认证，无需 client secret）。支持共享邮箱、headless 定时任务模式与大型文件保存目录配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Microsoft Graph 提供邮件、日历、联系人、任务与 SharePoint 工具
- 支持 PDF/Word/PPT/Excel 文档解析与大文件自动处理
- 五个收据/发票工具支持 headless 定时批量收集与幂等去重
- 提供 DXT 扩展（预构建或 dxt pack 打包）与 MCP JSON 两种接入方式

## 适用场景

- 在 Claude 中直接搜索、回复邮件并下载附件
- 让 AI 助手查看和管理 Outlook 日历日程
- 定时批量归档邮箱里的收据发票 PDF
- 通过邮件分享链接读取 SharePoint 文件

## 场景标签

`文档解析` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: A Model Context Protocol (MCP) server that enables AI assistants to interact with Microsoft Outlook email and calend
> L23: |DXT Extension|Claude Desktop users|
> L56: For CLI-based MCP clients (Claude Code, mcp CLI, etc.), configure the server directly.

## 星数曲线

```mermaid
xychart-beta
    title "XenoXilus/outlook-mcp 星数(近 5 点)"
    x-axis ["2026-11-11", "2026-11-13", "2026-11-16", "2026-11-19", "2026-12-10"]
    y-axis "stars" 29 --> 34
    line [30, 31, 32, 33, 33]
```

2026-11-11 30 → 2026-12-10 33（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `bc5cec2d7d8a` · [字段定义](../../DATASET.md)*
