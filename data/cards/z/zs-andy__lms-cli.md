# zs-andy/lms-cli

⭐ 13 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/zs-andy/lms-cli) · 个人维护 · 中文 README

**面向学生与 AI agent 的多校 LMS 命令行与 MCP 服务器**

统一的终端工具，跨 Canvas、Blackboard、Moodle 查询课程、公告、作业、成绩、文件与日历；同时提供默认只读的 MCP 服务器，供 Codex、Claude Code 等 agent 调用。默认 profile 为只读，可按 profile 分级开启写入（草稿/标准），写入带 --dry-run SHA-256 预检并需显式确认，测验与原始 HTTP 永久禁用。会话经 OS keychain 加密，安装器自带 Node.js，无需管理员权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 CLI 跨 Canvas/Blackboard/Moodle 查询课程、成绩、公告与文件
- 默认只读 MCP 服务器，写入需逐 profile 开启并带审计与 --confirm
- 粘贴任意学校/课程 URL 自动检测平台并配置，支持 Moodle 子路径
- 本地待办导出 .ics 日历，会话经 OS keychain 加密

## 适用场景

- 在终端一站式查询多所学校的课程、截止日期与成绩
- 让 Claude Code/Codex 等 agent 通过 MCP 只读读取学校 LMS 数据
- 跟踪公告中的日程变动并导出到本地日历
- 在国内或英文界面环境下使用中英双语登录窗口完成 SSO 认证

## 场景标签

 · 领域:教育/LMS 工具

## 证据(README 行号)

> L5: **Multi-school Canvas, Blackboard & Moodle CLI and default-read-only MCP server (with opt-in, audited upload & write
> L21: - **CLI-first & harness-agnostic (zero plugin required)**: Any shell-capable third-party agent harness (OpenCode, C

## 星数曲线

```mermaid
xychart-beta
    title "zs-andy/lms-cli 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-31"]
    y-axis "stars" 9 --> 14
    line [10, 11, 12, 13, 13]
```

2026-12-01 10 → 2026-12-31 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `610eda28edcf` · [字段定义](../../DATASET.md)*
