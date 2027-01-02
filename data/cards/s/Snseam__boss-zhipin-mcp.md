# Snseam/boss-zhipin-mcp

⭐ 185 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Snseam/boss-zhipin-mcp) · 个人维护 · 中文 README

**给招聘者的 BOSS 直聘 MCP 服务器：查进度、看变化、起草消息**

非官方的 BOSS 直聘招聘者 MCP Server 与配套 Skill，提供 17 个工具，可在 Claude Code、Codex、Claude Desktop、Cursor 等支持 MCP 的客户端中运行。核心能力包括查询本地招聘进度、增量比对新增/更新候选人、按编号读取简历摘要、起草面谈邀请、联系候选人（带编号与 URL 核对）以及带预览确认的删除流程。通过 Playwright 驱动浏览器访问平台，数据保存在本机；无账号时可用两位虚构候选人的只读演示；另提供实验性的 Docker Compose 私有化部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 17 个 MCP 工具覆盖进度查询、候选人变化、消息起草与删除流程
- 无账号演示模式：3 位虚构候选人、两个只读工具、退出即重置
- 联系与删除操作内置 expect_id/profile_url 核对与二次确认机制
- 支持 Docker Compose 私有化部署及 PostgreSQL/Supabase 连接器

## 适用场景

- 在 Claude Code 里用自然语言查询 BOSS 直聘招聘进度与新人选
- 增量比对上次基准之后新增或更新的候选人
- 生成面谈邀请草稿，人工核查后再发送
- 在私有部署环境中以只读工具查看候选人数据

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  BOSS 直聘 MCP Server 与招聘者 Skill
> L5:  在 Claude Code 或 Codex 里查本地进度、核对人选、起草面谈邀请。
> L10:  客户端配置 · 招聘者 Skill · 17 个工具 · 私有化部署（Experimental） · 排障

## 星数曲线

```mermaid
xychart-beta
    title "Snseam/boss-zhipin-mcp 星数(近 13 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2027-01-02"]
    y-axis "stars" 172 --> 186
    line [173, 174, 176, 177, 178, 179, 180, 181, 182, 183, 184, 185, 185]
```

2026-12-04 173 → 2027-01-02 185（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `9a0e2df5b410` · [字段定义](../../DATASET.md)*
