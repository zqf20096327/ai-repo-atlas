# cortexapps/engrams

⭐ 82 · Rust · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/cortexapps/engrams) · [官网](https://engramsfactory.com/) · 组织维护

**企业自托管的 AI 软件工厂：在自己的云里运行编程 agent**

由 Cortex 开源的自托管软件工厂，是 Devin 与 Factory.ai 的开源替代，运行在用户自己的云中。每个 agent 会话运行在独立的 Firecracker microVM 中，agent 空闲时对 VM 做内存与磁盘快照并销毁，下次提示到来时恢复（同主机 100 ms 内，跨主机 1-2 秒）。存储按内容寻址去重，基镜像只存一份。以产品形态提供：仪表盘、CLI/TUI、31 个内置连接器（CLI 与 MCP）、以及由定时/Slack/PR/webhook 触发的自动化流水线。会话镜像为 OCI 镜像加 agent harness，Claude Code 与 Codex 内置为 harness。隔离靠硬件级 KVM，出站流量经主机上的过滤代理。项目处于 0.x 阶段，接口会变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每个会话运行在独立 Firecracker microVM，硬件级 KVM 隔离
- 空闲会话快照后销毁，下次提示毫秒级恢复且不占运行成本
- 存储按哈希键去重，千个会话共享基镜像约 100 GiB 而非 4 TiB
- 仪表盘、CLI/TUI、31 个连接器与触发式自动化流水线

## 适用场景

- 在自己云上为编程 agent 提供带隔离的沙箱会话环境
- 通过 Slack 线程或 Pull Request 触发 agent 自动化任务
- 需要快照/恢复长时间运行 agent 会话的开发流程
- 替代托管沙箱服务而自行运行 agent 基础设施

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: engrams is the open source, self-hosted software factory, by Cortex.
> L7: It is an open source alternative to Devin and Factory.ai that runs in your own cloud. It runs Claude Code, Codex, or
> L20: - **It is a product, not a library.** A dashboard, tasks and profiles, a CLI and TUI, 31 built-in connectors (CLI a

## 星数曲线

```mermaid
xychart-beta
    title "cortexapps/engrams 星数(近 11 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-20"]
    y-axis "stars" 74 --> 83
    line [75, 76, 77, 78, 77, 78, 79, 80, 81, 82, 82]
```

2026-11-21 75 → 2026-12-20 82（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `ecc206830ce2` · [字段定义](../../DATASET.md)*
