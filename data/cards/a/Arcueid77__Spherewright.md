# Arcueid77/Spherewright

⭐ 13 · C# · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Arcueid77/Spherewright) · [官网](https://arcueid77.github.io/Spherewright/) · 个人维护 · 中文 README

**让外部 Agent 通过 MCP 控制戴森球计划游戏自动化的桥接器**

由 MCP 服务器与 BepInEx 插件组成的桥接器，将外部 Agent 接入《戴森球计划》：提供有界的生产、电力、物流、科研观测，确定性的配方/选址/依赖规划助手，以及带幂等对账与读回校验的原生建造、升级、采购动作。写入需 prepare-commit 流程，排除物品注入、瞬移等作弊路径；不支持 Dark Fog、联机与第三方 Mod 兼容验证。产品本身不嵌入 LLM，Plugin/MCP/Contracts 版本耦合，需同步升级。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 结构化观测 + 确定性规划助手 + 有界原生动作的三层设计
- 每次写入要求 prepare/commit 对账与读回校验，未知结果隔离
- 存档连续性：基于票据的续玩与 Journal 持久化
- 提供 Agent playbook 并嵌入 MCP 与发布包中

## 适用场景

- 让 Agent 按正常规则自动化建造戴森球结构
- 用有界观测与诊断排查生产链与电力问题
- 在受控环境下测试游戏自动化的写入安全模型

## 场景标签

 · 领域:游戏/自动化工具

## 证据(README 行号)

> L5: Spherewright connects an external Agent to **Dyson Sphere Program** through a matching MCP server and BepInEx Plugin
> L41: 1. Install the matching Plugin and MCP, register the executable, then confirm the connection with the read-only `sp

## 星数曲线

```mermaid
xychart-beta
    title "Arcueid77/Spherewright 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-31 13 → 2027-01-02 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `e01429189e4a` · [字段定义](../../DATASET.md)*
