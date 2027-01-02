# elsyegvirre/claw-shield

⭐ 162 · MIT · 推送 2026-12-29 · [GitHub](https://github.com/elsyegvirre/claw-shield) · 个人维护

**本地 AI agent 的零信任防火墙与沙箱，拦截危险命令**

为本地运行的 CLI AI agent 提供安全包装层：在密钥进入 LLM 上下文前自动遮蔽 .env、SSH 密钥与 API token；拦截 rm -rf、DROP TABLE、force push 等高风险命令并转为人工审批；每次 agent 会话前建立文件系统快照以支持回滚。以 Rust 编写，提供 Windows/Linux/macOS 原生二进制，通过 guard 命令包裹任意 agent，规则可在 guard.yaml 中按项目自定义。Web 审计面板与 Docker/MCP 插件仍在路线图中未完成。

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

- 密钥遮蔽：.env、SSH 密钥、API token 在进入 LLM 上下文前脱敏
- 破坏性命令拦截并要求人工审批
- 每次 agent 会话前自动文件系统快照，支持即时回滚
- guard.yaml 可自定义拦截路径与规则

## 适用场景

- 运行 open-interpreter、claude 等 CLI agent 时防止误删文件或泄漏密钥
- 限制 agent 执行危险 shell 命令与强制推送
- 为 agent 会话提供可回滚的文件系统快照

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: **Zero-trust firewall & sandbox for local AI agents.**
> L19: AI agents are great until they hallucinate a destructive shell command. **AgentGuard** wraps any CLI agent in a lig
> L43: Wrap any AI agent command with `guard`:

## 星数曲线

```mermaid
xychart-beta
    title "elsyegvirre/claw-shield 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 98 --> 167
    line [103, 162, 162]
```

2026-12-30 103 → 2027-01-02 162（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `a57285fb7582` · [字段定义](../../DATASET.md)*
