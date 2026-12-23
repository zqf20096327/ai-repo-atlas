# directionally-local/hotcell

⭐ 20 · TypeScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/directionally-local/hotcell) · [官网](https://directionallylocal.com/hotcell/) · 组织维护

**给 AI agent 提供自托管隔离沙箱，API 密钥不进入沙箱**

在自有硬件上运行 AI agent 隔离沙箱的 CLI 工具，支持 Docker、Firecracker（Linux/KVM）与 Apple VZ（macOS）三种隔离方式，统一接口管理多个 cell。核心机制是网关换钥：沙箱内只持有短期 token，真实 API 密钥留在宿主机并由 daemon 计量、限额、可吊销。提供 fleet 视图显示每个沙箱的 CPU/内存/成本，以及准入控制避免超载。密钥导入时需逐项确认 gateway/inject/skip 三种策略；非 HTTP 协议与请求签名类凭证不受网关保护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 网关换钥机制：沙箱内仅持短期 token，真实密钥留在宿主机并可计量、限额、吊销
- Docker、Firecracker、Apple VZ 三种隔离后端统一接口
- 一键创建多个隔离 cell，各自独立分支并预装 Autopilot
- 准入控制拒绝超量预订，显示每沙箱实时 CPU/内存/成本

## 适用场景

- 在同一台机器上并行运行多个编码 agent，各自隔离互不影响
- 让 agent 执行不可信代码时不暴露真实 API 密钥
- 团队协作时按仓库分支批量创建沙箱跑任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: **Sandboxes for AI agents, on your own hardware.** A Mac Mini on your desk, a cloud VM, a bare-metal box — as many i
> L56: - **Keys stay out.** Sandboxes reach LLMs and GitHub through a gateway that swaps a per-sandbox token for the real 
> L58: - **Containers or microVMs** — Docker everywhere, Firecracker (Linux/KVM) and Apple VZ (macOS) for VM-grade isolati

## 星数曲线

```mermaid
xychart-beta
    title "directionally-local/hotcell 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-19", "2026-12-23"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-11-24 19 → 2026-12-23 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `d58b2b8de330` · [字段定义](../../DATASET.md)*
