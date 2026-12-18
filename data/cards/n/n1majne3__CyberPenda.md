# n1majne3/CyberPenda

⭐ 65 · Go · MIT · 推送 2026-12-15 · [GitHub](https://github.com/n1majne3/CyberPenda) · [官网](https://cyberpenda-demo.vercel.app) · 个人维护

**自托管渗透测试 agent：本地控制面+沙箱工具执行**

面向授权渗透测试的自托管 agent 工作区，由 Go 守护进程（pentestd，SQLite 存储）、React 仪表盘和 Codex/Claude Code/Pi 三种运行时插件组成。关键机制包括项目级 scope 与审批、Goal/Step/Fact Blackboard 结构化记录、Docker/Podman 沙箱 runner（工具在沙箱内执行而非经守护进程代理）与显式 opt-in 的 host runner。数据默认留在本机，支持 macOS/Linux/Windows 源码构建与 Docker Compose 部署，附 TSecBench Hosted 评测镜像构建流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Codex、Claude Code、Pi 三种声明式运行时插件
- 沙箱 runner（Docker/Podman）隔离运行时主目录、工作目录与进程环境
- Goal/Step/Fact Blackboard 与带 Receipt 的 FGS 更新机制
- 项目 scope 与审批作为一等产品概念，数据默认存于本地 SQLite

## 适用场景

- 红队/AppSec 工程师在本机运行有 scope 约束的渗透测试会话
- 已使用 Codex/Claude Code/Pi 的团队需要带审批的渗透 agent 会话
- 不希望目标凭据与浏览器会话发送到云端 agent 的场景

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: **Self-hosted pentest agent** for **authorized** testing: a Go control plane, React dashboard, and Codex / Claude Co
> L44: |`pentestd`|Local HTTP daemon: SQLite store, Runtime Harness, FGS receiver, embedded UI|
> L50: |Runtime plugins|Declarative adapters (Codex, Claude Code, Pi, fake)|

## 星数曲线

```mermaid
xychart-beta
    title "n1majne3/CyberPenda 星数(近 13 点)"
    x-axis ["2026-11-19", "2026-11-23", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 29 --> 68
    line [32, 33, 43, 50, 53, 54, 55, 59, 60, 61, 63, 65, 65]
```

2026-11-19 32 → 2026-12-18 65（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `4dd1fa44269a` · [字段定义](../../DATASET.md)*
