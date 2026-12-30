# shifulegend/claude-ready

⭐ 320 · Shell · MIT · 推送 2026-12-28 · [GitHub](https://github.com/shifulegend/claude-ready) · 个人维护

**为 Claude Code 用户一键审计仓库并生成 CLAUDE.md 配置**

以 Claude Code 技能形式提供的仓库初始化工具：在目标仓库运行 /claude-ready 后先做只读审计（检查 manifests、git 状态、既有 Claude 配置、测试/lint 命令、敏感路径与 MCP 服务器），输出 Gap Report（标记可提交的密钥、隐藏部署指令、开启写入的数据库服务器），随后通过 3-5 个问题确认配置，合并写入 CLAUDE.md、路径作用域规则、allow/ask/deny 权限与 hooks。支持 --dry-run 预览，不覆盖已有文件。依赖 Claude Code CLI、Git、Bash 与 jq。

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

- 只读审计生成 Gap Report，标记密钥与危险配置
- 写入 CLAUDE.md、路径作用域规则、权限规则与 hooks
- 支持 --dry-run 预览与全局/单仓库/symlink 安装
- 提供 Node/TypeScript 与 Python 起始模板及行为/安全测试套件

## 适用场景

- 新仓库接入 Claude Code 前生成测试/lint 命令与规则
- 限制 AI 访问 .env 等敏感路径并减少重复授权确认
- 为团队生成统一的 Claude Code 配置与 hooks

## 场景标签

`代码生成` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L11: Run `/claude-ready` once in any repo so Claude Code knows your exact test commands, stops nagging you to approve sa
> L30: 1. **Launch Claude Code** inside your target repository and run `/claude-ready`.
> L46: * `CLAUDE.md`: Exact build, test, and lint commands plus non-obvious repo conventions (under 80 lines).

## 星数曲线

```mermaid
xychart-beta
    title "shifulegend/claude-ready 星数(近 21 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 63 --> 343
    line [86, 115, 137, 149, 161, 165, 170, 172, 175, 176, 177, 178, 179, 180, 182, 183, 182, 273, 301, 311, 320]
```

2026-12-01 86 → 2026-12-30 320（+234）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `0462c6bf588a` · [字段定义](../../DATASET.md)*
