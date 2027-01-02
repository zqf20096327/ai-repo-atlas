# Perry2004/project-alice

⭐ 20 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Perry2004/project-alice) · [官网](https://alice.perryz.net) · 个人维护 · 中文 README

**把 AI agent 放入可编排仿真世界进行评测的沙箱平台**

Project ALICE 提供基于 microVM 的隔离 Linux 客户机环境，其中所有 DNS、TLS 和网页流量由 world.yaml 在运行时拦截并即时生成，用于让用户编排的世界与信息投放给被评测的 agent。支持暂停/推进客户机时钟、断点恢复运行，并实时检视 agent 的思考、工具调用与渲染页面，提供 Web UI 与 CLI 两种操作方式。当前仅支持 Apple Silicon macOS（darwin/arm64），需 Node 24 与 pnpm。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 真实 microVM 内运行隔离 Linux 客户机，含 bash、工具与持久文件
- 所有 DNS/TLS/网页流量由 world.yaml 拦截并即时生成
- 客户机时钟可暂停、恢复与快进
- Web UI 与 Trace Viewer 实时检视思考、工具调用与渲染页面

## 适用场景

- 在可控仿真环境中评测 agent 的工具调用与决策行为
- 构造虚构信息场景观察 agent 的反应与安全表现
- 录制并回放 agent 运行的完整 trace 时间线

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5:  Drop an AI agent into a world you composed. Real environment, fake information.
> L20:  All DNS, TLS, and web traffic is intercepted and generated on the fly from <code>world.yaml</code>.
> L31: > **Requires:** Apple Silicon macOS ( darwin/arm64 ) and Node 24 + `pnpm`. Support for other OSes and architectures

## 星数曲线

```mermaid
xychart-beta
    title "Perry2004/project-alice 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 21
    line [4, 6, 20, 20]
```

2026-12-30 4 → 2027-01-02 20（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `3b8d44657409` · [字段定义](../../DATASET.md)*
