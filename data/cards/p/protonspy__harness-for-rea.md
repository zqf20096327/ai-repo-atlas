# protonspy/harness-for-rea

⭐ 48 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/protonspy/harness-for-rea) · 个人维护

**编排器+沙盒专家双 Agent 的逆向分析桌面/终端应用**

面向拥有或获授权分析目标软件的用户：以聊天下达任务，编排器负责规划、编写并运行辅助代码，专家 Agent 在 Docker 容器内做逆向分析，其报告以 JSON 契约校验并附可复现的测试向量，补丁经批准后才落盘。专家默认使用 REA 逆向 MCP 服务器（覆盖原生二进制、Android、.NET、Electron、JS），可通过 MCP 只读桥接 Cheat Engine 与 IDA Pro。所有事件记录于 SQLite/JSONL；要求 Docker、Claude 订阅与编排器 provider 的 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双 Agent 分工：编排器规划，专家在 Docker 沙盒内分析
- 报告带 JSON 契约校验与字节级测试向量回放（replay_vectors）
- REA MCP 服务器支持原生/Android/.NET/Electron/JS 目标
- 只读桥接 Cheat Engine 内存读取与 IDA Pro 数据库

## 适用场景

- 理解遗留系统并移植或重实现其功能
- 对自有二进制或 APK 做逆向工程分析
- 在授权下调试并分析闭源软件行为

## 场景标签

`编码 Agent` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L18: A desktop app and a terminal UI for deep analysis of software you own or are authorized to study:
> L27: |**The specialist**|a provider's model, Hopper by default, as an agent in the app whose every command and tool runs
> L29: REA is a reverse engineering MCP server for native binaries,

## 星数曲线

```mermaid
xychart-beta
    title "protonspy/harness-for-rea 星数(近 16 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-18"]
    y-axis "stars" 29 --> 49
    line [30, 31, 32, 34, 36, 37, 38, 39, 41, 42, 43, 45, 46, 47, 48, 48]
```

2026-11-19 30 → 2026-12-18 48（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `3d448670b63b` · [字段定义](../../DATASET.md)*
