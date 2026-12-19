# avivsinai/jenkins-cli

⭐ 107 · Go · MIT · 推送 2026-12-19 · [GitHub](https://github.com/avivsinai/jenkins-cli) · [官网](https://github.com/avivsinai/jenkins-cli) · 个人维护

**给 Jenkins 运维者的 GitHub CLI 风格终端管理工具**

jk 是单个 Go 二进制的非官方 Jenkins CLI，提供多控制器上下文切换、任务搜索、触发与跟踪构建、日志流与过滤、制品下载、测试报告、凭据/节点/队列/插件管理，输出支持 human/JSON/YAML 与 --jq/--template 脚本化。命令结构对齐 GitHub CLI（gh）。认证基于 Jenkins API token，支持浏览器 SSO 场景下的 token 工作流、WAF/IAP front door 配置，token 默认存于 OS keychain。另提供 Claude Code / Codex CLI 可用的 AI Coding Skill 安装包。版本为 0.x，companion plugin、JCasC、events、metrics 未包含。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单 Go 二进制，输出支持 JSON/YAML/--jq/--template 脚本化
- 多控制器上下文管理与任务跨文件夹搜索
- API token 认证兼容 Google OAuth/OIDC 等 SSO 与 front door 代理
- 提供 Claude Code / Codex CLI 可安装的 AI Coding Skill

## 适用场景

- 在终端触发、跟踪、总结 Jenkins 流水线构建
- 脚本化批量管理凭据、节点、队列与插件
- 在 SSO/WAF 代理后的 Jenkins 上做命令行认证
- 让 Claude Code 或 Codex CLI agent 调用 Jenkins 操作技能

## 场景标签

 · 领域:开发工具/CI-CD

## 证据(README 行号)

> L12: `jk` is a single Go binary for Jenkins operators. Search jobs across folders, trigger and follow runs, stream logs,
> L24: - **Discovery-first runs** – filter with `--filter`, bound history with `--since`, group by parameters, and attach 
> L70: ### AI Coding Skill

## 星数曲线

```mermaid
xychart-beta
    title "avivsinai/jenkins-cli 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-12-10", "2026-12-18", "2026-12-19"]
    y-axis "stars" 100 --> 108
    line [101, 102, 103, 107, 107]
```

2026-11-20 101 → 2026-12-19 107（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `f487b794d5b8` · [字段定义](../../DATASET.md)*
