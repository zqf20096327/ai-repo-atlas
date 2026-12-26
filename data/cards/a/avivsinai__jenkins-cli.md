# avivsinai/jenkins-cli

⭐ 107 · Go · MIT · 推送 2026-12-25 · [GitHub](https://github.com/avivsinai/jenkins-cli) · [官网](https://github.com/avivsinai/jenkins-cli) · 个人维护

**给 Jenkins 运维者的 gh 风格终端 CLI：管理任务、运行、日志与凭证**

单一 Go 二进制的 Jenkins 命令行工具，面向 Jenkins 运维人员：跨文件夹搜索 job、触发与跟踪构建、流式查看日志、下载产物、管理凭证/节点/队列/插件，输出支持 human/JSON/YAML 并提供 --jq、--template 等脚本化选项。命令结构与交互对齐 GitHub CLI（gh）。通过 Jenkins REST API 与 API token 认证，支持多控制器上下文切换、浏览器 SSO（Google OAuth/OIDC/Okta）下先建 API token 的登录流程，以及 WAF/SSO 代理/Google IAP 前门配置。当前 0.x 版本，Companion plugin、JCasC、events、metrics 未包含。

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

- 多控制器上下文管理与 API token 认证，支持 SSO 前门（WAF/IAP）配置
- gh 风格命令结构，输出支持 JSON/YAML/--jq/--template
- 按源码 SHA 轮询并锁定构建的 run watch，含明确退出码契约
- 提供 Claude Code / Codex CLI 的 AI Coding Skill 安装

## 适用场景

- 在终端里搜索、触发并跟踪 Jenkins 流水线构建
- 批量下载构建产物并查看聚合测试报告
- 管理凭证、节点、队列与插件等平台运维操作
- 在 Google OAuth/OIDC SSO 环境下用 API token 登录 Jenkins

## 场景标签

 · 领域:DevOps/CI-CD 工具

## 证据(README 行号)

> L12: `jk` is a single Go binary for Jenkins operators. Search jobs across folders, trigger and follow runs, stream logs,
> L70: ### AI Coding Skill
> L72: Install the `jk` skill for Claude Code or Codex CLI:

## 星数曲线

```mermaid
xychart-beta
    title "avivsinai/jenkins-cli 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-10", "2026-12-18", "2026-12-26"]
    y-axis "stars" 101 --> 108
    line [102, 103, 107, 107]
```

2026-11-27 102 → 2026-12-26 107（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `2fe3c120186c` · [字段定义](../../DATASET.md)*
