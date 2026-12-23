# yjcho9317/nworks

⭐ 28 · TypeScript · Apache-2.0 · 推送 2026-11-15 · [GitHub](https://github.com/yjcho9317/nworks) · 个人维护

**给 AI agent 与终端提供 LINE WORKS 操作能力的 MCP 服务器与 CLI**

面向 LINE WORKS（NAVER WORKS）的 MCP 服务器与 CLI，提供 36 个工具，覆盖消息、日历、云盘、邮件、任务、看板与通讯录。通过 User OAuth 与 Service Account 两种认证方式访问 API，支持 scope 预设与合并式重新登录。CLI 命令支持 --json 输出与 --dry-run 测试，可嵌入脚本与 CI/CD 流程。需在 LINE WORKS Developer Console 注册应用（Client ID/Secret），机器人消息发送需管理员批准；为非官方社区维护项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 36 个 MCP 工具覆盖消息/日历/云盘/邮件/任务/看板/通讯录
- User OAuth 与 Service Account 双认证，scope 预设一键登录
- CLI 全命令支持 --json 解析与 --dry-run 试运行
- 支持环境变量配置，适配 CI/CD 与无交互场景

## 适用场景

- 让 Claude/Cursor 等 MCP 客户端直接读写 LINE WORKS 日历与邮件
- 在 GitHub Actions 中部署后向团队频道发送通知
- 用脚本向全体成员批量发送站会提醒
- 通过 AI agent 查询云盘文件并上传下载

## 场景标签

`Agent 框架` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L14: Full-featured MCP server for LINE WORKS (NAVER WORKS).
> L17: nworks lets **external** AI agents (Claude, Cursor) and your terminal *operate* LINE WORKS from the outside — compl
> L58: ## AI Agent Integration (MCP Server)

## 星数曲线

```mermaid
xychart-beta
    title "yjcho9317/nworks 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-23"]
    y-axis "stars" 27 --> 30
    line [29, 28, 28]
```

2026-11-24 29 → 2026-12-23 28（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `fda3a32401e6` · [字段定义](../../DATASET.md)*
