# oyasmi/pipiclaw

⭐ 20 · TypeScript · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/oyasmi/pipiclaw) · [官网](https://www.npmjs.com/package/@oyasmi/pipiclaw) · 个人维护 · 中文 README

**常驻钉钉与本地 API 的个人 AI 研发助手运行时**

运行在用户自有开发机或服务器上的自托管 AI 助手运行时：以钉钉 Stream 模式与 OpenAI Responses 兼容 Web API 为两大交互渠道，附带轻量终端控制台。它统筹用户已有的订阅账号、API Key 与本机安装的 Coding Agent CLI，在后台执行长耗时任务（standard/optimize/compete/evolve 四种模式），提供长期记忆、按天工作日记、SQLite FTS5 全文检索、Cron 定时巡检、Git worktree 隔离的子智能体委派，以及不经过大模型的硬控制命令（/stop、/steer 等）。需要 Node.js >= 22.19.0，支持 Linux/macOS（Windows 走 WSL2），数据以纯文本存于 ~/.pipiclaw/。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 钉钉 AI Card 实时流式交互 + OpenAI Responses 兼容 Web API 双渠道
- 探测并统一调度本机已安装的 Claude Code / Codex / Cursor / Antigravity CLI
- 长期记忆、工作日记与 SQLite FTS5 全文检索，支持 30 天观察期与物理删除
- 后台长程任务四种模式，带预算、步数与异常熔断保护

## 适用场景

- 出门时通过手机钉钉交办任务并在后台持续跟进
- 把快问快答与攻坚任务分配给不同档位的模型或 CLI
- 用 Cron 巡检本地仓库并在异常时自动推送报告
- 隔离管理公司项目、副业与实验等多个项目上下文

## 场景标签

`AI 助手` `编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **住进钉钉、开放 Responses API 的全天候个人 AI 研发助手**
> L25: **Pipiclaw 把这些碎片串成一个真正属于你的个人助手**：它常驻在你的开发机或服务器上，以**钉钉**（免公网 IP 随时随地交互）与 **OpenAI Responses 兼容 Web API**（本地 Unix Soc
> L182: - **OpenAI Responses 兼容 Web API**：内置本机 Unix Socket 与可选 HTTP/WS 接口，直接用官方 Python / JS `openai` SDK 从自动化脚本、CI 或自定义前端接

## 星数曲线

```mermaid
xychart-beta
    title "oyasmi/pipiclaw 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-26 20 → 2026-12-25 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `3fdd4f1ed262` · [字段定义](../../DATASET.md)*
