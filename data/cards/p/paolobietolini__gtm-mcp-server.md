# paolobietolini/gtm-mcp-server

⭐ 195 · Go · BSD-3-Clause · 推送 2026-12-03 · [GitHub](https://github.com/paolobietolini/gtm-mcp-server) · 个人维护

**将 LLM/MCP 客户端接入 Google Tag Manager API 的管理服务器**

通过 MCP 协议把客户端连接到 Google Tag Manager API，可检查容器、创建和更新工作区实体、创建版本，并在显式确认后发布版本；默认提供 64 个工具（全部开启为 94 个），覆盖 GTM v2 106 个方法中的 101 个，有意排除账户用户权限相关方法。支持 stdio 与 HTTP 两种传输，认证方式包括浏览器 Google OAuth 和服务账户。另附带 gtm-cli 命令行工具，提供 delete/publish 确认、--dry-run 等防护机制。项目处于维护模式，仅合并安全修复。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实现 GTM v2 API 106 个方法中的 101 个，默认 64 个工具
- 支持 stdio、HTTP+OAuth、HTTP+服务账户等多种部署模式
- 附带 gtm-cli 命令行工具，无需服务器托管
- 写入命令需 --confirm，支持 --dry-run 预览

## 适用场景

- 通过自然语言管理 GTM 容器、标签、触发器和变量
- 团队或代理机构以各自 Google 身份协作管理 GTM
- 用脚本或 CI 以服务账户自动化 GTM 操作
- 在版本发布前审查工作区变更与合并冲突

## 场景标签

 · 领域:开发者工具/营销基础设施接入

## 证据(README 行号)

> L25: GTM MCP Server connects MCP clients to the Google Tag Manager API. It can
> L29: The repository also ships `gtm-cli`, a command-line tool

## 星数曲线

```mermaid
xychart-beta
    title "paolobietolini/gtm-mcp-server 星数(近 13 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-20", "2026-11-21", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 178 --> 196
    line [182, 179, 186, 187, 188, 189, 190, 191, 192, 193, 194, 195, 195]
```

2026-11-02 182 → 2026-12-05 195（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `16fe9ef62b09` · [字段定义](../../DATASET.md)*
