# Limbo0x01/osm

⭐ 138 · Go · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Limbo0x01/osm) · 个人维护

**终端里的开源漏洞赏金 AI agent：侦察、挖洞、取证**

osm 是运行在终端的开源 bug bounty / 渗透测试 / CTF agent：在 bubblewrap 沙箱内执行真实命令、读取返回并推进侦察、爬取、漏洞测试流程，对 IDOR、XSS、SSRF、SQL 注入等类别用真实证据自证（模型不决定何为漏洞）。内置 94 个 playbook 与离线知识库，提供四种执行模式、最多 4 个 helper agents、可复用的经验教训存储。要求 Linux 与 Go 1.22+ 构建，支持托管 API 或本机模型服务；任何可调用工具的模型皆可，benchmark 与自测脚本随仓库提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对 IDOR、XSS、SSRF、SQL 注入等 8 类漏洞以真实证据自证，94 个 playbook 覆盖更多类别
- 沙箱限制：文件只读、网络仅达 scope 内目标，四种执行权限模式
- 支持任意模型：Claude、GPT、Gemini、OpenRouter 或本机模型服务，每请求约 1.1K token 开销
- Claude Code 可通过 MCP 引导 osm，最多 4 个 helper agents 并行分工

## 适用场景

- 在授权的 bug bounty 范围内自动侦察并寻找访问控制漏洞
- CTF 练习靶场中自动化取证拿 flag
- 接入本地模型离线做渗透测试任务
- 将 osm 挂为 Claude Code 的 MCP server 让 Claude 引导测试方向

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L31: osm is an open-source bug bounty agent (bugbounty, pentesting and CTF). It runs real commands, reads what comes bac
> L181: - **Linux.** The sandbox is bubblewrap, which is Linux-only.
> L183: - **A model that can call tools**: an API key for a hosted model, or a model server on your machine (see below).

## 星数曲线

```mermaid
xychart-beta
    title "Limbo0x01/osm 星数(近 6 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 31 --> 147
    line [40, 80, 96, 109, 117, 138]
```

2026-12-21 40 → 2026-12-27 138（+98）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `91e7084bdcdd` · [字段定义](../../DATASET.md)*
