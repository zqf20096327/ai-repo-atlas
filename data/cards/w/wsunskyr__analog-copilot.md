# wsunskyr/analog-copilot

⭐ 13 · Python · NOASSERTION · 推送 2026-12-02 · [GitHub](https://github.com/wsunskyr/analog-copilot) · 个人维护 · 中文 README

**给模拟 IC 设计者的 Cadence Virtuoso MCP 工具底座**

面向模拟集成电路设计工程师的 MCP 底座（Harness foundation），衔接 Cadence Virtuoso 环境：只读发现本地/远程 Virtuoso 与 PDK、整理 layermap/corner/验证规则；后台批处理与设计者 GUI 并存，遇到编辑锁自动隔离到沙箱副本；将长时仿真验证与聊天进程解耦，用持久状态卡与签名回执对抗超时和断连；支持从原理图到物理验证的全流程入口，可挂接任意 MCP 兼容 AI 客户端，并在 ~/.analog-copilot/ 下扩展私有 PDK 与知识库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 只读 PDK 接入：自动发现 Virtuoso 环境与 PDK，不改动原始库
- 后台批处理遇到 .cdslck 锁自动隔离到沙箱副本，不覆盖人工编辑
- 长任务持久状态卡与密码学签收回执，抗超时/断连
- 可在交互确认与无人值守模式间热切换，无需重启服务

## 适用场景

- 让 AI agent 在本地 Virtuoso 环境里跑仿真、优化与物理验证
- 夜间批跑大量验证任务且不干扰白天手工编辑
- 积累私有 PDK 配置与设计经验知识库

## 场景标签

`Agent 框架` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L5: An open-source **analog IC Harness foundation (MCP)** for **Cadence Virtuoso** — handling deterministic EDA workflow
> L24: - **Open, Locally Extensible & Living Knowledge**: Attaches cleanly to any MCP-compatible AI coding harness without
> L30: analog-copilot serve                 # start the loopback MCP & durable job server (127.0.0.1:18440)

## 星数曲线

```mermaid
xychart-beta
    title "wsunskyr/analog-copilot 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-14", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-31"]
    y-axis "stars" 2 --> 14
    line [3, 5, 7, 8, 10, 11, 12, 13, 13]
```

2026-12-03 3 → 2026-12-31 13（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `2d118f585078` · [字段定义](../../DATASET.md)*
