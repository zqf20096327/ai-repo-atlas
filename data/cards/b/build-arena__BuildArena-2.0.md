# build-arena/BuildArena-2.0

⭐ 45 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/build-arena/BuildArena-2.0) · [官网](https://build-arena.github.io/ConstructionChallenge/) · 组织维护 · 中文 README

**让 AI Agent 在 Besiege 中进行工程建造的物理沙盒竞技场**

BuildArena 2.0 是一个连接 Besiege 物理沙盒游戏的工程建造环境：为 AI Agent 提供从游戏自动启动、机器建造、闭环控制、遥测到时间线回放的端到端工作流，接口形式为 Python 接口与 MCP 工具，由 BuildArena ToolKit 与 Besiege CLI 驱动。仓库不包含游戏本体，需用户自备已安装的 Steam 版 Besiege 及两个 DLC，并订阅指定 Workshop MOD（ToolKit item 3795335349）。面向使用 AI Agent 参与建造任务与 Construction Challenge 提交的用户，附带 BuildArena 1.0（ICML 2026）基准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 为 AI Agent 提供 MCP 工具与 Python 接口，覆盖建造、运行、控制、遥测、回放
- 一键 setup 完成路径配置、方块数据收集与两次游戏内验证测试，生成 mcp.json
- Agent 可在游戏内放置与命名相机并切换视角（place_camera/preview_cameras）
- 支持方块缩放与移位等进阶建造操作，并有相对变换规则约束

## 适用场景

- 让 MCP 客户端中的 Agent 在 Besiege 里建造并仿真机器
- 参加 Construction Challenge 的轨道返回火箭等任务并提交 .bsg 机器
- 复现仓库自带的火箭/车辆/航天飞机自动建造示例

## 场景标签

`模型评测` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: It gives AI agents an end-to-end engineering workflow in
> L16: replay**, with a Python interface and **MCP tools**. Powered by

## 星数曲线

```mermaid
xychart-beta
    title "build-arena/BuildArena-2.0 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-05", "2026-12-23", "2026-12-29"]
    y-axis "stars" 41 --> 46
    line [42, 43, 44, 45, 45]
```

2026-11-30 42 → 2026-12-29 45（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `2f55a6dbfb15` · [字段定义](../../DATASET.md)*
