# skalenetwork/microsandbox-reef

⭐ 27 · Rust · MIT · 推送 2026-12-08 · [GitHub](https://github.com/skalenetwork/microsandbox-reef) · [官网](https://reef.clawbits.ai) · 组织维护

**在自有服务器的 microVM 沙箱中以可审核策略运行 AI agent**

reef 是一个 CLI 工具，用于在自有服务器上的 microsandbox microVM 中运行 AI agent（如 OpenClaw、Hermes）。核心机制是 TOML 角色（role）文件：声明镜像、资源、agent 可访问的域名（egress 白名单）与可使用的密钥，每个 agent 从已审核的角色版本创建；无守护进程，变更命令内联收敛，VM 可在 reef 之外存活。提供 agent 创建/ssh/日志/端口转发、密钥轮换、fleet 声明式收敛与多主机 TUI 控制台。运行依赖宿主预装 microsandbox 的 msb 及 KVM 支持。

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

- TOML 角色文件集中定义镜像、资源、egress 域名白名单与密钥绑定
- DNS 强制的出站白名单，密钥经 host 侧替换，guest 只见占位符
- 无守护进程设计，命令内联收敛，agent 记录与事件日志在 VM 之外保留
- 跨 ssh 主机的 TUI 控制台与 fleet 声明式收敛

## 适用场景

- 在自有服务器上以审核过的网络策略运行 OpenClaw 或 Hermes agent
- 限制 agent 只能访问指定域名并只能使用绑定到该域名的密钥
- 集中查看与操作多台主机上的 agent fleet

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L1: # reef
> L7: A **role** is a TOML file: the image, the resources, the domains an agent may
> L10: microsandbox microVM on

## 星数曲线

```mermaid
xychart-beta
    title "skalenetwork/microsandbox-reef 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-09", "2026-12-21"]
    y-axis "stars" 25 --> 28
    line [26, 27, 27]
```

2026-11-22 26 → 2026-12-21 27（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8be3cec96e25` · [字段定义](../../DATASET.md)*
