# Zeyad-Azima/CodingAgentCenter

⭐ 3 · Go · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/Zeyad-Azima/CodingAgentCenter) · 个人维护

**自托管的编码 agent 会话备份与迁移控制台**

自托管的 Dashboard，集中管理多台机器上 Claude Code、OpenCode、Codex CLI、Gemini CLI、Pi 五种编码 agent 的会话数据：按计划快照备份（去重、清理规则、可选加密异地副本）、全文检索、对话查看、跨设备复制/迁移（重写路径与 session ID，写入前提供 dry-run 预览）。部署为一个 Docker 容器加每机一个常驻 agent，数据不出局域网，无云服务与遥测。提供 REST API 与 MCP 接口，支持 TOTP 双因素登录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聚合五种工具的会话为一个可搜索列表，支持 hourly 快照与去重存储
- 跨设备迁移会话：路径/ID 重写、dry-run diff、O_EXCL 不覆盖写入
- 备份各工具的 agent 环境（skills、plugins、MCP servers、配置），可按条目恢复
- 提供 REST API 与 MCP 服务器，含只读/完全访问的分应用密钥

## 适用场景

- 换电脑或重装系统后恢复编码 agent 的历史会话
- 在工作站开始任务、在笔记本上用 --resume 继续
- 集中备份并检索团队多台设备上的 agent 配置与技能

## 场景标签

 · 领域:开发者工具/agent 会话管理

## 证据(README 行号)

> L13: Coding agents keep their conversations in local files and databases, one format per tool, one copy per machine. Cha
> L103: |**API and MCP**|REST at `/api/v1` and an MCP server for AI apps, with per-app keys (read-only or full access). Se

## 星数曲线

```mermaid
xychart-beta
    title "Zeyad-Azima/CodingAgentCenter 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `6076f0bf66aa` · [字段定义](../../DATASET.md)*
