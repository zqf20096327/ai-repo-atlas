# darek225/muse-pc-app

⭐ 5 · Rust · MIT · 推送 2026-12-13 · [GitHub](https://github.com/darek225/muse-pc-app) · 个人维护

**让 Muse 云端 Agent 安全操控 Windows PC 的桌面应用**

Windows 桌面应用（Tauri），为 Muse 云端 Agent 提供经过授权的 PC 接入：通过 Cloudflare Worker + Durable Object 的 WebSocket 中继实现外网可达，仅出站 443 端口，无需开放入站端口。Agent 可按优先级使用 CLI/API、PowerShell/Python 脚本、MCP、Windows UI Automation 与原始鼠标键盘输入（单次审批最多 50 步批量执行）。内置审批卡片、审计日志、安全凭据保管与一键暂停；空闲时 CPU 占用接近 0。明确声明专为 Muse 构建，非通用 Agent 桥接。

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

- 五种执行通道：CLI/API、脚本、MCP 双向托管、UI Automation、原始输入
- 审批卡片+完整审计日志+凭据不落 agent 的安全模型
- Cloudflare 中继使 PC 从任意位置可达，无需配置入站端口
- 断线重连与长任务监督（进程输出缓冲、stdin、故障恢复）

## 适用场景

- 远程让 Agent 在家用/办公 PC 上执行构建、渲染、GUI 操作
- 需要审批与审计机制授权 Agent 执行敏感操作
- 在 NAT 或企业防火墙后无公网 IP 的情况下远程接入 PC

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L3: A standalone Windows app that gives Muse a full, permissioned link to a PC, and puts the Muse chat on that PC. One i
> L5: The cloud agent thinks; the PC app acts. The goal is simple: let Muse do anything on the PC that a good engineer sit
> L19: 3. MCP, hosted both ways

## 星数曲线

```mermaid
xychart-beta
    title "darek225/muse-pc-app 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-24", "2026-12-26"]
    y-axis "stars" 4 --> 7
    line [5, 6, 5, 5]
```

2026-12-16 5 → 2026-12-26 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `daf73e0fd94a` · [字段定义](../../DATASET.md)*
