# avivsinai/jenkins-cli

⭐ 107 · Go · MIT · 推送 2026-12-25 · [GitHub](https://github.com/avivsinai/jenkins-cli) · [官网](https://github.com/avivsinai/jenkins-cli) · 个人维护

**供 Jenkins 运维者在终端管理任务与日志的 CLI**

jk 是面向 Jenkins 操作员的单二进制 Go CLI，提供 gh 风格的命令结构：跨文件夹搜索构建、触发与跟随运行、流式查看日志、下载产物、查看测试报告，以及管理凭证、节点、队列与插件；输出支持 human/JSON/YAML 并提供 --jq 与 --template。支持多控制器上下文切换、API token 认证、SSO 场景下的 token 流程与前置网关（WAF/IAP）Bearer 头。随仓库附带可安装到 Claude Code 或 Codex CLI 的技能包。README 明确这不是官方 Jenkins CLI，JCasC、事件与指标等功能未包含。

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

- 单 Go 二进制，支持 human/JSON/YAML 输出与 --jq、--template 脚本化
- 多控制器上下文管理与 API token 认证，兼容 Google OAuth/OIDC 等 SSO 场景
- 支持前置网关（WAF/SSO 代理/Google IAP）的 Bearer 头配置
- 附带可安装到 Claude Code / Codex CLI 的 jk 技能包

## 适用场景

- 在终端搜索、触发并跟随 Jenkins 流水线构建
- 批量下载构建产物与汇总测试报告
- 管理多 Jenkins 控制器的凭证、节点与队列
- 在 SSO 或 WAF 前置环境下做脚本化认证

## 场景标签

 · 领域:开发者工具/CI-CD

## 证据(README 行号)

> L12: `jk` is a single Go binary for Jenkins operators. Search runs across folders, trigger and follow them, stream logs,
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `130477a7d040` · [字段定义](../../DATASET.md)*
