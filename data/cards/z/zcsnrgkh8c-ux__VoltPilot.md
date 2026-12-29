# zcsnrgkh8c-ux/VoltPilot

⭐ 9 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/zcsnrgkh8c-ux/VoltPilot) · 个人维护 · 中文 README

**面向 AI Agent 的零许可证 OpenDSS 配电网计算 MCP 服务器**

基于 OpenDSS（dss-python）的 MCP 服务器，为 Claude Desktop、Cursor、VS Code 等 MCP 兼容 Agent 提供 9 个确定性配电网工具：交流潮流、二分搜索 DER 承载力、短路/SCR 筛查、24 小时 QSTS 时序、多目标缓解方案对比与跨工况证伪（review_proposal）。所有结果附不可变 SQLite run_id 与 .dss SHA-256 台账以保证可追溯。通过 uvx 或 pip 安装，可选 --cn 中国国标/电价扩展包与 Streamlit 审查工作台。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 个 MCP 工具覆盖潮流、承载力、短路、QSTS、证伪与审计报告
- 每次计算输出不可变 SQLite run_id + .dss SHA-256 台账
- 内置 IEEE13/34/123 与中国 10kV 示例馈线，支持加载本地 .dss 模型（沙箱校验）
-  refusal 错误附带 next_action 提示，指导 Agent 下一步调用

## 适用场景

- 让 AI Agent 直接运行 IEEE 标准馈线的潮流与 PV 承载力计算
- 对缓解方案做日落后跨工况证伪审查
- 生成带 run_id 证据包的审计报告用于教学与计算复核

## 场景标签

 · 领域:能源/电力系统工具

## 证据(README 行号)

> L17: VoltPilot is an open-source **Model Context Protocol (MCP) server** backed by OpenDSS (`dss-python`). It gives Clau
> L115: - **Opt-in Packs:** `--cn` adds `estimate_bess_economics` (China provincial 10 kV TOU + QSTS-coupled opportunity c

## 星数曲线

```mermaid
xychart-beta
    title "zcsnrgkh8c-ux/VoltPilot 星数(近 7 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 6 --> 13
    line [7, 9, 11, 12, 10, 9, 9]
```

2026-12-10 7 → 2026-12-29 9（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `e010a59e0597` · [字段定义](../../DATASET.md)*
