# rhgo1749/hermes-antigravity-acp

⭐ 25 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/rhgo1749/hermes-antigravity-acp) · 个人维护

**让 Hermes Agent 通过官方 ACP 接入 Antigravity 模型的插件**

一个 Hermes Agent 模型提供者插件，通过标准 ACP v1 JSON-RPC over stdio 连接 Google 官方 Antigravity ACP 服务器，无需补丁 Hermes Core 或重写私有传输。默认 Parked-MCP 引擎将工具执行保留在 Hermes 侧，Replay 引擎可显式选择；提供会话延续、服务端播报的实时模型发现、跨平台安装器与 SHA-256 校验下载。要求 Hermes >=0.21.6、Python 3 与 Git；README 明确本项目与 Google 无隶属关系，且本版本无已发布的端到端认证/推理验证结果。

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

- 通过标准 ACP v1 JSON-RPC over stdio 接入官方 Antigravity ACP 服务器
- 双引擎设计：Parked-MCP 默认，Replay 显式选择，支持别名解析
- 服务端播报的实时模型发现与按会话的作用域延续
- 插件设置含 20+ 可配置项及环境变量覆盖，含 effort 模型折叠

## 适用场景

- 在 Hermes Agent 的提供者选择器中切换使用 Antigravity 模型
- 在会话与委托子会话中保持 ACP 会话连续性
- 对插件行为做超时、重试、预热等运维参数调优

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: Use Google's **official Antigravity ACP server** as a model provider for
> L8: Hermes Agent, through standard
> L42: Requires Hermes `>=0.21.6`, Python 3, Git and a supported target.

## 星数曲线

```mermaid
xychart-beta
    title "rhgo1749/hermes-antigravity-acp 星数(近 18 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 2 --> 27
    line [4, 5, 8, 9, 10, 13, 16, 15, 16, 17, 18, 20, 21, 22, 23, 24, 25, 25]
```

2026-12-02 4 → 2026-12-27 25（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f7423fbaddf7` · [字段定义](../../DATASET.md)*
