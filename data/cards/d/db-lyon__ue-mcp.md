# db-lyon/ue-mcp

⭐ 545 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/db-lyon/ue-mcp) · [官网](https://ue-mcp.com/) · 个人维护

**让 AI 助手通过 MCP 操作 Unreal 编辑器的工具服务器**

开源的 Model Context Protocol 服务器，将 UE5 编辑器能力暴露给 AI 客户端：封装 Epic 原生 2705 个工具并新增 1632+ 动作，覆盖关卡、Blueprint、材质、Niagara、地形、Sequencer 与构建等操作；支持把多步骤串成可回滚的 flow，带写入守卫与源码资产保护。提供两种用法：Windows 专用的 Studio 桌面聊天客户端（内置 agent、每回合检查点、审批提示），或接入既有 AI 客户端（需 Node.js 20+，UE 5.4-5.9）。MIT 许可，模型费用由用户自有账号或 API key 承担。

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

- 封装 Epic 原生 2705 个工具并新增 1632+ 动作，共 4337+ 操作
- 支持多步骤 flow 编排与失败回滚、写入守卫与资产保护
- Studio 客户端每回合检查点并可回退，shell 命令与文件编辑需审批
- 提供 ue-mcp init 向导与 doctor 诊断命令

## 适用场景

- 用自然语言让 AI 在打开的 UE 项目里搭关卡、建材质、跑构建
- 把重复的编辑器操作串成可复用、可回滚的流程
- 同时驱动多个编辑器实例批量执行任务

## 场景标签

 · 领域:游戏开发/AI 工具链

## 证据(README 行号)

> L13: UE-MCP is a free, open-source Model Context Protocol server for Unreal Engine 5. It connects AI assistants like Cla
> L55: Model Context Protocol is an open standard that lets AI assistants call external tools. UE-MCP is the tool server t

## 星数曲线

```mermaid
xychart-beta
    title "db-lyon/ue-mcp 星数(近 20 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 501 --> 549
    line [505, 508, 512, 513, 514, 517, 520, 523, 526, 530, 533, 535, 536, 537, 540, 541, 542, 544, 545, 545]
```

2026-11-17 505 → 2026-12-16 545（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `07da49358e66` · [字段定义](../../DATASET.md)*
