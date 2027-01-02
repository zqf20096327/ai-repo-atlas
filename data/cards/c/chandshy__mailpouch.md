# chandshy/mailpouch

⭐ 21 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/chandshy/mailpouch) · [官网](https://www.npmjs.com/package/mailpouch) · 个人维护

**MCP 服务器：让 AI 客户端在权限管控下访问 Proton Mail**

通过 Proton Bridge 的本地 IMAP/SMTP 接口或任意 IMAP 邮箱，将邮件以 MCP 工具形式暴露给 AI 客户端，本地运行、凭据留在本机。提供 83 个分类工具加 3 个元工具、stdio/HTTP 两种传输、5 档权限预设（默认只读）、破坏性工具需人工确认、Agent 提权须经浏览器 UI 或终端审批，并带设置向导、托盘图标、定时发信与本地 FTS5 全文索引。注意：非 Proton 官方工具，Bridge 需付费 Proton 套餐。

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

- 83 个分类工具 + 3 个元工具，覆盖读信、写信、归档、分析
- 5 档权限预设与破坏性工具人工确认，Agent 无法自我提权
- stdio / HTTP 双传输，HTTP 客户端走 OAuth+PKCE 或服务账号
- 支持多账号热切换、定时发信与 remind_if_no_reply 跟进

## 适用场景

- 让 Claude 等 MCP 客户端汇总本周老板来信并起草回复
- AI 按规则把订单确认邮件移入指定文件夹
- 定时发信并在 3 个工作日无回复时提醒跟进

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Mailpouch connects AI agents to Proton Mail through Proton Bridge or to an IMAP mailbox. It runs on your machine. Ma
> L34: Proton Mail encrypts your email end-to-end, which means no third-party API can read it. Proton Bridge solves this b
> L61: - **Up to 86 tools** — 83 canonical tools across 11 categories plus 3 always-available meta-tools (`setup_status`, 

## 星数曲线

```mermaid
xychart-beta
    title "chandshy/mailpouch 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-13", "2026-12-19", "2026-12-20", "2026-12-31", "2027-01-02"]
    y-axis "stars" 16 --> 22
    line [17, 18, 19, 20, 21, 21]
```

2026-12-04 17 → 2027-01-02 21（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `001740d64a78` · [字段定义](../../DATASET.md)*
