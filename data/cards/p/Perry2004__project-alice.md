# Perry2004/project-alice

⭐ 26 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Perry2004/project-alice) · [官网](https://alice.perryz.net) · 个人维护

**在可编排的模拟微 VM 环境中运行并评估 AI agent**

Project ALICE 是一个 agent 沙箱/评估平台：在隔离的 Linux microVM 中运行 AI agent，guest 内提供真实 bash、工具与持久文件；所有 DNS、TLS 与网页流量依据 world.yaml 在本地实时拦截并生成，构成"真实环境、虚构信息"的可控世界；支持暂停/推进 guest 时钟、实时查看每次思考、工具调用与渲染页面。要求 Apple Silicon macOS 与 Node 24 + pnpm，通过 Web UI 或 CLI 配置 API、世界与运行，也可让 agent 依 SKILL.md 自行完成安装。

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

- 真实 microVM 隔离环境，含 bash、工具与持久文件
- 基于 world.yaml 动态拦截并生成全部 DNS/TLS/网页流量
- 世界时间控制：暂停 guest 时钟、恢复运行、向前跳跃
- 完整可观测：实时查看思考、工具调用与渲染页面

## 适用场景

- 评估 agent 在虚构但逼真的网页环境中的行为
- 研究 agent 面对自指/安全类情境（如发现自身权重被召回）的决策
- 以可复现、可回放的方式调试 agent 的工具调用轨迹

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5:  Drop an AI agent into a world you composed. Real environment, fake information.
> L18:  🖥️ Real microVM
> L22:  All DNS, TLS, and web traffic is intercepted and generated on the fly from <code>world.yaml</code>.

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `270b78e40f99` · [字段定义](../../DATASET.md)*
