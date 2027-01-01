# shifulegend/claude-ready

⭐ 324 · Shell · MIT · 推送 2026-12-28 · [GitHub](https://github.com/shifulegend/claude-ready) · 个人维护

**一键审计仓库并生成 Claude Code 配置的技能**

面向 Claude Code 用户的仓库配置脚手架技能：运行 /claude-ready 后先做只读审计（检查清单文件、git 状态、已有 Claude 配置、测试/ lint 命令、敏感路径、MCP 服务器），输出 Gap Report 标记可提交的密钥等风险，再通过 3-5 个问答确认默认项，最后合并写入 CLAUDE.md、路径级规则、allow/ask/deny 权限与 hooks。支持 --dry-run 预览，不覆盖已有工作；依赖 Claude Code CLI、Git、Bash 和 jq。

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

- 只读审计生成 Gap Report，标记可提交密钥与敏感配置
- 生成 CLAUDE.md、路径级规则、权限 allow/ask/deny 与 hooks
- 支持 --dry-run 预览及全局/单仓库两种安装范围
- 自带 validate.sh 校验器与行为/安全/hook 测试套件

## 适用场景

- 新仓库接入 Claude Code 前统一生成项目规则与权限
- 防止 AI 助手读取 .env 等敏感路径或执行危险操作
- 团队共享一套仓库级 Claude Code 配置

## 场景标签

 · 领域:开发者工具/AI 编码配置

## 证据(README 行号)

> L11: Run `/claude-ready` once in any repo so Claude Code knows your exact test commands, stops nagging you to approve sa
> L61: Claude Code CLI, Git, Bash, and `jq` (for command hooks).

## 星数曲线

```mermaid
xychart-beta
    title "shifulegend/claude-ready 星数(近 21 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 119 --> 342
    line [137, 149, 161, 165, 170, 172, 175, 176, 177, 178, 179, 180, 182, 183, 182, 273, 301, 311, 320, 324, 324]
```

2026-12-03 137 → 2027-01-01 324（+187）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `c1e8c1fc0986` · [字段定义](../../DATASET.md)*
