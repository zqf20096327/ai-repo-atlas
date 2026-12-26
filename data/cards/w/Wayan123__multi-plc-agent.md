# Wayan123/multi-plc-agent

⭐ 53 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/Wayan123/multi-plc-agent) · 个人维护

**让 AI agent 在 9 家 PLC 编程工具中写梯形图的 MCP 服务器**

以 MCP 协议把多套 PLC 工程软件接入 AI agent：为每个工具启动独立 MCP 服务器并加厂商前缀（如 mitsubishi_、siemens_），聚合为一个服务器暴露。GX Works2、TIA Portal、CX-Programmer 三个后端复用既有第三方项目，其余位于 backends/ 目录。每个后端保留各自的审批流程与安全检查，路由层不暴露操作在线 PLC 或删除项目内容的工具。支持状态标注要求经真实软件验证：程序写入、0 错误编译、读回一致。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11 个工具、9 家厂商平台的梯形图写入后端，统一 MCP 暴露
- 每个后端独立审批流与安全检查，不暴露操作在线 PLC 或删除项目的工具
- 支持条目需经真实软件验证（写入、0 错误编译、读回匹配）
- 提供按厂商组织的可复现示例目录与证据清单

## 适用场景

- 让 Claude 等 agent 在 GX Works2/TIA Portal 中生成并编译梯形图程序
- 按示例目录复现数字/模拟 I/O、交通灯等 PLC 教学案例
- 为多个厂商 PLC 工具统一接入一套 MCP 工具集

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: One MCP server that lets an AI agent write ladder logic in many PLC engineering tools: Mitsubishi GX Works2, Siemens
> L7: multi-plc-agent starts one MCP server per tool, gives every tool a vendor prefix (`mitsubishi_`, `siemens_`, `omron_

## 星数曲线

```mermaid
xychart-beta
    title "Wayan123/multi-plc-agent 星数(近 22 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 17 --> 56
    line [20, 21, 20, 21, 22, 26, 28, 31, 33, 34, 35, 36, 40, 41, 43, 45, 47, 48, 49, 51, 52, 53]
```

2026-11-27 20 → 2026-12-26 53（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8d1f03b06959` · [字段定义](../../DATASET.md)*
