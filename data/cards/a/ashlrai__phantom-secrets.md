# ashlrai/phantom-secrets

⭐ 21 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ashlrai/phantom-secrets) · [官网](https://phm.dev/secrets) · 个人维护

**防 AI 编码代理泄露 API 密钥的本地保险库与代理**

在本地运行的开发者安全工具：将 .env 中受管理的密钥移入本地保险库（优先 OS 凭据存储，否则加密文件），原位留下 phm_ 占位符；phantom exec 在 127.0.0.1 启动代理，仅在匹配路由的 auth 头注入真实值，代理与 MCP 均不返回密钥明文。为 Claude Code、Cursor、Windsurf、Codex、Gemini CLI 提供一键 MCP 配置命令，并提供 agent doctor、check 日志扫描等诊断命令。限制：不覆盖未纳管文件、同用户其他进程等威胁；Linux keyutils 条目重启后不保留。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- phantom init 将 .env 值移入本地保险库并替换为 phm_ 占位符
- 本地代理仅在匹配路由的 auth 头注入密钥，会话结束即失效
- 为 Claude Code/Cursor/Windsurf/Codex/Gemini CLI 提供一键 MCP 配置命令
- phantom check --log 定位转录/日志中的凭据形状且不打印值

## 适用场景

- 使用 AI 编码工具时防止 .env 密钥进入代理转录或工具调用
- 团队仓库在接入 agent 前用 agent doctor 做合规度检查
- 扫描已有 agent 会话日志中的密钥泄漏痕迹

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: Phantom Secrets replaces managed secrets in `.env` with `phm_` placeholders. Agents and apps read those placeholders
> L29: Phantom Secrets is the credential layer in the AshlrAI open-source ecosystem. It installs as `phantom`. The separat
> L176: Phantom ships an MCP server so AI coding tools can inspect value-blind metadata

## 星数曲线

```mermaid
xychart-beta
    title "ashlrai/phantom-secrets 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-10", "2026-12-31", "2027-01-01"]
    y-axis "stars" 19 --> 22
    line [20, 21, 20, 21, 21]
```

2026-12-03 20 → 2027-01-01 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `34a8b17aa9c6` · [字段定义](../../DATASET.md)*
