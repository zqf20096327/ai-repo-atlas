# tyxben/arcana

⭐ 233 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/tyxben/arcana) · [官网](https://tyxben.github.io/arcana/) · 个人维护 · 中文 README

**LLM agent 的生产级 Python 运行时：预算控制与断点恢复**

面向 LLM agent 的 Python 运行时库，将运行时定位为 Agent OS：LLM 负责策略，运行时负责强制边界。核心机制包括发送请求前的硬性 USD/token 预算门控、基于 SQLite 的暂停与跨进程恢复检查点、按模型缓存折扣计费、L0–L3 上下文压缩与大输出的分页 recall、MCP 工具的子进程隔离与权限策略。以 PyPI 包分发，要求 Python 3.11+，附 CLI、2,200+ 测试与 21 个示例脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 硬性 USD/token 预算门控，超限转为 SQLite 检查点并跨进程恢复
- 8 家 provider 共用单一适配器，含缓存感知计费与跨 provider 回退
- MCP 工具子进程隔离、权限策略与凭据剥离
- L0–L3 上下文压缩加离窗原文存储与分页 recall

## 适用场景

- 长时运行 agent 的成本硬上限与预算暂停恢复
- 需要读取 200KB+ 工具输出且不能静默截断的场景
- 多 provider 切换且保持工具调用与计费一致
- 对 MCP 服务器做安全隔离与权限门控

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Production Python runtime for LLM agents — hard USD/token budgets with zero-infra SQLite pause/resume, cache-aware
> L31: Arcana treats the runtime like an **Agent OS**: **the LLM owns strategy** (direct answer when one call suffices, mu

## 星数曲线

```mermaid
xychart-beta
    title "tyxben/arcana 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-27", "2027-01-02"]
    y-axis "stars" 231 --> 234
    line [232, 233, 233]
```

2026-12-26 232 → 2027-01-02 233（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `0480a92a3428` · [字段定义](../../DATASET.md)*
