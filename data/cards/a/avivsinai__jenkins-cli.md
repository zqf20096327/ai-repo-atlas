# avivsinai/jenkins-cli

⭐ 102 · Go · MIT · 推送 2026-11-24 · [GitHub](https://github.com/avivsinai/jenkins-cli) · [官网](https://github.com/avivsinai/jenkins-cli) · 个人维护

**面向 Jenkins 操作者的 gh 风格终端 CLI**

单个 Go 二进制 jk，通过 Jenkins REST API 提供终端内的作业搜索、触发与跟踪运行、日志流式查看、制品下载、测试报告汇总，以及凭据、节点、队列、插件管理；输出支持 human/JSON/YAML 并带 --jq、--template 等脚本化选项。命令结构与 GitHub CLI 对齐。认证基于 Jenkins API token，支持多控制器 context 切换、OS 钥匙串存储、SSO/WAF 前门（IAP/OIDC）代理场景。README 明确声明这不是 Jenkins 官方 CLI，配套插件、JCasC、事件与指标功能不在本二进制内，版本停留在 0.x。另提供可安装到 Claude Code/Codex CLI 的技能包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单 Go 二进制：作业搜索、触发运行、日志流、制品与测试报告操作
- 多控制器 context 管理与 OS keychain/token 环境变量等无头认证
- SSO/前门（Google IAP、OIDC、WAF 代理）与 front_door token_command 支持
- 提供 Claude Code/Codex CLI 可安装的 AI coding skill

## 适用场景

- 在终端管理多个 Jenkins 控制器的作业、构建与制品
- 为 agent/自动化脚本提供 JSON/YAML 结构化的 Jenkins 操作命令
- 在 SSO 或前门代理保护的企业 Jenkins 环境中做 token 认证

## 场景标签

 · 领域:开发者工具/CI-CD

## 证据(README 行号)

> L12: `jk` is a single Go binary for Jenkins operators. Search jobs across folders, trigger and follow runs, stream logs,
> L14: This is not the official Jenkins CLI (`jenkins-cli.jar`; jenkins.io).
> L72: Install the `jk` skill for Claude Code or Codex CLI:

## 星数曲线

```mermaid
xychart-beta
    title "avivsinai/jenkins-cli 星数(近 10 点)"
    x-axis ["2026-10-26", "2026-10-28", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-15", "2026-11-21", "2026-11-28"]
    y-axis "stars" 94 --> 103
    line [95, 96, 97, 95, 98, 99, 100, 101, 102, 102]
```

2026-10-26 95 → 2026-11-28 102（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `cd2c1f059bbe` · [字段定义](../../DATASET.md)*
