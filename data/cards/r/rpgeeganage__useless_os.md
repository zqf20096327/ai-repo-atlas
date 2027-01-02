# rpgeeganage/useless_os

⭐ 4 · Rust · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/rpgeeganage/useless_os) · [官网](https://useless-os.github.io/) · 个人维护

**把 Debian 计算机作为 A2A/A2C 代理交给 AI agent 使用**

将一台 Debian 主机或容器呈现为可被外部 agent 调用的代理：通过 A2A 委派任务、A2C 调用受许可的工具，按调用者提供隔离的工作区、历史与任务访问，操作者以签名策略限定可用动作。附带实验性软件工厂，可生成 Python worker、在沙箱中构建与测试项目并返回签名证据。提供 Core（无模型直连工具）、Local（llama.cpp 本地推理）、ISO/Pi 镜像等构建形态，支持 Docker、OpenShell、gVisor、Kata 隔离适配器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 A2A/A2C 协议将 Debian 设备作为 agent 目标暴露，带能力发现与 agent card
- 按调用者的工作区隔离与签名策略权限控制
- 实验性软件工厂：生成 worker、沙箱构建测试、签名证据与金丝雀发布
- 多种构建形态：Core 无模型、Local 本地 llama.cpp 推理、ISO/VM/Pi 镜像

## 适用场景

- 把自己的硬件注册为一台 agent 可委派任务与读日志的设备
- 让 agent 在沙箱中构建项目、跑测试并返回可核验的签名证据
- 为多个外部 agent 分别开通独立的 enrollment 与工作区
- 在小板卡上把沙箱工作委派给远程网关

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L14: **Useless OS presents a Debian computer as an agent.** Another agent can delegate a task with A2A or call a permitt
> L20: **Agent software factory · Experimental on main.** A resident or paired agent can give the computer one objective a
> L32: **One runtime, different hardware.** Feature flags and capacity adapt work to a device or container. Small boards c

## 星数曲线

```mermaid
xychart-beta
    title "rpgeeganage/useless_os 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `f0053a009419` · [字段定义](../../DATASET.md)*
