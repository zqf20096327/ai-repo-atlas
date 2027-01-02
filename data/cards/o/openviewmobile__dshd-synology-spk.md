# openviewmobile/dshd-synology-spk

⭐ 5 · Shell · MIT · 推送 2026-11-29 · [GitHub](https://github.com/openviewmobile/dshd-synology-spk) · 组织维护

**把 DeepSeek Harness 以原生 SPK 包运行在群晖 DSM 7.2 上**

将 DeepSeek Harness (dsh) web agent 打包为 Synology DSM 7.2 的原生 SPK 安装包，内置 Node 24 运行时，以非特权包用户运行、仅绑定 loopback，无需 Docker 或 Container Manager。通过 Package Center 完成安装、升级、启停与开机自启，提供 dshd CLI 查看状态/令牌/日志/诊断；网关复用 DSM 登录 cookie 免二次登录。提供 x86_64 与 armv8 两种 SPK；armv8 实机启动与真实模型 API 调用尚未验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生 SPK 打包，无需 Docker/Container Manager/Node.js
- 内置 Node 24 运行时，运行时不下载任何内容
- dshd CLI 提供 status/token/logs/doctor/restart 子命令
- 复用 DSM cookie 与 SynoToken 经 DSM nginx 反代免二次登录

## 适用场景

- 在群晖 NAS 上自托管 DeepSeek Harness agent
- NAS 上不想安装 Docker/Container Manager 时以包形式部署
- 通过 DSM HTTPS 同源访问本地 agent 服务

## 场景标签

 · 领域:NAS 自托管/部署工具

## 证据(README 行号)

> L11: This package runs the DeepSeek Harness web agent as a
> L132: The package bundles the official Node 24 runtime and `@deepseek-ai/dsh`; it does
> L34: - Port registration and a `dshd` CLI for status, token, logs, and diagnostics.

## 星数曲线

```mermaid
xychart-beta
    title "openviewmobile/dshd-synology-spk 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-23", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-16 3 → 2027-01-02 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `2eabd40f8f82` · [字段定义](../../DATASET.md)*
