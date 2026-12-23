# yeasy/ask

⭐ 28 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/yeasy/ask) · 个人维护

**为多 AI agent 统一发现、扫描与安装技能的包管理器**

用 Go 编写的 CLI 工具，解决多个 agent（Claude Code、Cursor、Codex、Copilot 等 19 个）之间技能不通用的问题：一条命令安装技能并自动链接到各 agent，`ask.lock` 记录 commit 与内容哈希以复现安装。内置 69 条规则的安全扫描器（密钥、反弹 shell、提示注入等），安装前对文件评分 A–F，F 级默认拦截。支持 Web UI（`ask serve`）与 Wails 桌面应用、私有仓库、GitHub Enterprise 与 CI 门禁。除 git 外无运行时依赖。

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

- 一条命令将技能同步到 19 个 agent，跨 agent 共享本地文件
- 69 条安全规则扫描，安装前信任评分 A–F，F 级阻断
- `ask.lock` 锁定 commit 与内容哈希，支持 `lock-install` 复现安装
- 提供 Web 服务器与 Wails 桌面应用两种图形界面

## 适用场景

- 在同一项目中让 Claude Code 与 Cursor 共用一套技能
- 安装第三方技能前做安全扫描与来源审计
- CI 流水线中对技能变更做安全门禁
- 离线或企业内网环境管理私有技能源

## 场景标签

 · 领域:AI agent 生态/开发工具

## 证据(README 行号)

> L5:  One command. Every agent.
> L49: |**🤖 19 Agents, One CLI**|Install once, auto-sync to Claude, Cursor, Codex, Copilot, Windsurf, Gemini CLI, OpenClaw
> L51: |**🛡️ Security Scanner**|69 documented rules for secrets, reverse shells, `curl \|sh`, exfiltration, prompt injecti

## 星数曲线

```mermaid
xychart-beta
    title "yeasy/ask 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-11-28", "2026-12-23"]
    y-axis "stars" 26 --> 29
    line [27, 28, 28]
```

2026-11-24 27 → 2026-12-23 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `362a4dd3cca8` · [字段定义](../../DATASET.md)*
