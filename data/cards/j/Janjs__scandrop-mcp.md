# Janjs/scandrop-mcp

⭐ 40 · TypeScript · 推送 2026-12-10 · [GitHub](https://github.com/Janjs/scandrop-mcp) · [官网](https://scandrop.janjs.dev/) · 个人维护

**让 LLM 理解室内 3D 扫描的 MCP 服务器**

Scandrop 是一个 MCP 服务器：接收 .glb/.gltf 房间扫描，用代码计算几何（采样表面点、识别地板与家具、生成带尺寸的场景图），并向 agent 提供放置检查、测距、路径与可达面积等 MCP 工具，使模型基于确定性测量而非猜测作答。支持本地（uv 安装，扫描不离开磁盘）与远程服务器两种运行方式，附带 3D 可视化页面、Web 应用与独立 CLI/HTTP API。限制包括家具标签靠规则推断、放置检查不考虑高度、不检测门。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 11 个 MCP 工具：onboard/upload、free space 搜索、check_fit、measure、find_path、find_reachable_floor 等
- 几何在代码中计算，模型读取测量结果而非猜测
- 本地与远程双模式；远程扫描测量后删除，图最多保留 7 天
- 附带 3D 可视化页面（蓝/红标注结果与尺寸线）及独立 CLI、HTTP API

## 适用场景

- 对着房间扫描问「哪里放得下床头柜/书架」
- 检查轮椅宽度能否到达厨房等位置
- 估算扫地机器人可达的地面面积占比
- 在装修前测量房间尺寸与地板面积

## 场景标签

`多模态` · 领域:感知与多模态

## 证据(README 行号)

> L3: Scandrop is an MCP server that lets any LLM answer questions about a 3D scan of a room, like "Where can I fit a beds
> L374: Your agent sends Scandrop a 3D scan and gets back a graph of the room. The graph holds the floor outline and each 
> L5: Give it a `.glb` or `.gltf` scan, for example one captured with Polycam. Scandrop finds the floor and the furniture,

## 星数曲线

```mermaid
xychart-beta
    title "Janjs/scandrop-mcp 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-24", "2026-12-26"]
    y-axis "stars" 39 --> 42
    line [41, 40, 40]
```

2026-11-27 41 → 2026-12-26 40（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `7a92a96605a9` · [字段定义](../../DATASET.md)*
