# righteousKayle/civ6-agent-platform

⭐ 4 · TypeScript · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/righteousKayle/civ6-agent-platform) · 个人维护 · 中文 README

**连接本地模型与文明6单机对局的 AI agent 平台**

由 Civ6AdvisorProbe 模组、MCP 桥接层、LangGraph agent（Xiaowen）与 React 控制台组成，将本地模型或托管 API 接入 Windows 单机对局：读取游戏状态、规划回合、执行 50 种原生动作并在游戏内回读验证。内置 1,488 条游戏代码目录与 11 类知识导入，记录回合数据到 PostgreSQL；经验（lessons）经离线回放盲评与对局内验证（提升/回归阈值）后跨对局复用，模型权重保持固定。仅支持 Windows 离线单机对局，写操作绑定 session/turn/request ID。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 个 MCP 工具、50 种原生动作，执行后回读游戏状态验证
- 三种模式：advise_only / manual / auto 控制代理代玩程度
- 经验库生命周期：检索引用、离线回放盲评、对局内晋升/退役阈值
- 同存档多对局对比与回合复盘（分数、token 用量、执行记录）

## 适用场景

- 让本地模型代打文明6回合，在控制台审核并修改每步决策
- 记录多局对局数据，对比不同模型或不同策略的表现
- 沉淀跨对局经验：候选经验经离线测试后再投入后续对局
- 把游戏规则百科与中文译名导入控制台辅助规划

## 场景标签

 · 领域:游戏/AI agent

## 证据(README 行号)

> L5: **An open-source AI agent platform for Civilization VI (Civ 6).** The Civilization VI mod and MCP server connect loc
> L119: **Xiaowen works with local models and hosted APIs.** Use an endpoint that supports streaming OpenAI-compatible Cha
> L138: 1. Install Civilization VI on Windows (Gathering Storm recommended). Enable OpenSSH Server and verify SSH key acce

## 星数曲线

```mermaid
xychart-beta
    title "righteousKayle/civ6-agent-platform 星数(近 3 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-24"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-19 3 → 2026-12-24 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `b1feef6a61fc` · [字段定义](../../DATASET.md)*
