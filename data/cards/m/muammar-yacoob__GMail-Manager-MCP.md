# muammar-yacoob/GMail-Manager-MCP

⭐ 10 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/muammar-yacoob/GMail-Manager-MCP) · [官网](https://www.npmjs.com/package/@spark-apps/gmail-manager-mcp) · 个人维护

**让 Claude 管理邮箱的 MCP 服务器：批量清理/归档/退订**

基于 Model Context Protocol 的 Gmail 管理服务器，通过 npm 包或本地构建运行，接入 Claude Code 与 Claude Desktop 等 MCP 客户端。提供搜索、批量删除/归档/打标、过滤器管理、真实一键退订、草稿撰写、附件下载与上传 Drive、Calendar 事件操作等约 30 个工具。发送功能默认关闭，需设 GMAIL_ENABLE_SEND=1 启用；本地缓存基于 Gmail historyId 校验保证一致性；依赖用户自建 Google OAuth 凭据并授权 mail/calendar/drive.file 三个 scope。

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

- 通过 MCP 向客户端暴露约 30 个 Gmail/Calendar/Drive 工具
- 通过发件方 List-Unsubscribe 端点实现真实一键退订
- 发送默认关闭、批量删除优先走可回收的 Trash
- 基于 historyId 的本地缓存校验，避免重复下载

## 适用场景

- 让 Claude 按条件批量清理推广邮件和旧通知
- 为常来的发件人创建标签与过滤器规则
- 通过对话阅读邮件并起草带附件的回复
- 在 Claude 里查询和创建日历事件、找共同空闲时段

## 场景标签

 · 领域:邮件/办公效率工具

## 证据(README 行号)

> L16: Gmail Manager MCP provides **direct access** to your Gmail inbox through the Model Context Protocol, allowing you t
> L66: **Claude Code**, one line, nothing to install first:
> L119: Add to your MCP client config file (Claude Desktop example):

## 星数曲线

```mermaid
xychart-beta
    title "muammar-yacoob/GMail-Manager-MCP 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-04"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-03 10 → 2026-12-04 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `b2b7c97bf846` · [字段定义](../../DATASET.md)*
