# BaaRai/ARTEX

⭐ 54,789 · Go · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/BaaRai/ARTEX) · 个人维护

**自托管 LLM 多智能体渗透测试平台，产出带证据的发现**

ARTEX 是自托管的 LLM 驱动渗透测试平台：planner 将目标分解为 intent，worker 调用真实工具执行并回写，构成事件驱动的闭环引擎。核心机制包括资产图与探索图双图架构（由 anchors 关联）、记录 MITM 代理与浏览器扩展捕获 HTTP 流量作为发现证据、人工审批门/scope 规则/token 预算等约束自治行为。单 Go 二进制内嵌 Next.js UI，依赖 PostgreSQL，通过 Docker Compose 三命令部署。社区延续自 Autumn-27/ARTEX，AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- planner/worker 双角色闭环引擎，跨唤醒保留的 todolist 攻击链
- 资产图+探索图双图架构，anchors 关联证据与资产
- 记录型 MITM 代理与浏览器扩展捕获请求/响应证据
- 多 LLM worker 轮换、故障转移与人工审批门

## 适用场景

- 对授权目标执行自治化渗透测试并保留证据链
- 漏洞赏金项目中管理资产覆盖与测试进度
- 需要人工审批与 scope 控制的红队自动化

## 场景标签

`多智能体` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L22: ARTEX is a self-hosted, LLM-driven penetration testing platform. It is not a chat wrapper around
> L36: - **Self-hosted and model-agnostic.** One Go binary with the Next.js UI embedded, PostgreSQL,
> L159: The engine is event-driven: any graph change wakes the planner, workers claim and execute intents,

## 星数曲线

```mermaid
xychart-beta
    title "BaaRai/ARTEX 星数(近 27 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 22741 --> 57702
    line [25654, 27159, 29252, 30746, 32172, 32803, 33389, 34253, 35814, 37080, 38323, 39462, 40541, 42175, 43177, 44888, 45957, 46657, 47461, 48676, 49670, 50659, 51528, 52604, 53589, 54789, 54789]
```

2026-11-30 25,654 → 2026-12-29 54,789（+29,135）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `376eac6770a1` · [字段定义](../../DATASET.md)*
