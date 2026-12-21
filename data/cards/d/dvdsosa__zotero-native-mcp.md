# dvdsosa/zotero-native-mcp

⭐ 19 · TypeScript · MIT · 推送 2026-11-08 · [GitHub](https://github.com/dvdsosa/zotero-native-mcp) · [官网](https://github.com/dvdsosa/zotero-native-mcp#readme) · 个人维护

**连接 Zotero 10+ 与 MCP 客户端的本地读写 MCP server**

面向 Zotero 10+ 用户的 MCP 服务器：通过 Zotero 10 内置本地 API（127.0.0.1）读写文献库，提供 28 个工具覆盖集合、条目、回收站、附件与标签管理，支持搜索、读取 PDF 全文、创建条目并附加本地 PDF。无需 Zotero 插件、API key 或云端同步；要求 Zotero 在运行并开启本地通信设置，Node.js 22+。写入操作有数据修改风险，README 要求先备份文献库。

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

- 通过 Zotero 10 原生本地 API 离线读写文献库
- 提供 28 个工具：集合/条目/回收站/附件/标签/保存的搜索
- 无需 Zotero 插件、zotero.org API key 或云同步
- 删除默认移入回收站可恢复，带备份与永久删除风险说明

## 适用场景

- 让 Claude Code/Cursor 等助手检索并整理我的 Zotero 文献库
- 让 AI 读取文献 PDF 全文并自动归类到集合
- 批量整理标签或从磁盘附加 PDF 到文献条目

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: **An MCP server that reads *and writes* your Zotero 10+ library, entirely offline.**
> L11: Connect Zotero to Claude, Claude Code, Cursor, or any Model Context Protocol
> L22: Zotero 10 added **write support to its built-in local API**. Before that, every

## 星数曲线

```mermaid
xychart-beta
    title "dvdsosa/zotero-native-mcp 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-29", "2026-12-10", "2026-12-12", "2026-12-21"]
    y-axis "stars" 12 --> 20
    line [13, 14, 15, 16, 17, 19, 19]
```

2026-11-22 13 → 2026-12-21 19（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `4a6ea20d9d41` · [字段定义](../../DATASET.md)*
