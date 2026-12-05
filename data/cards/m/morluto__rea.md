# morluto/rea

⭐ 489,503 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/morluto/rea) · [官网](https://rea.tools) · 个人维护

**逆向工程 MCP 工具集：让 agent 检查二进制与应用行为**

REA 通过 MCP 服务器把用户的 agent 连接到一组检查工具，覆盖原生二进制、JavaScript/Electron 应用、.NET 程序集、网站、Android 应用与固件；也提供终端 CLI 使用同样工具。原生反编译依赖 Hopper/Ghidra/IDA/Kuna 中的既有安装（setup 经批准可安装 Hopper），静态 JavaScript 与 .NET 检查无需原生分析引擎。分析在本地运行，结果附证据与局限性说明，agent 可据此解释行为、构建并测试实现。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 0.6 天,年发版 37,259 位贡献者
- 涨星:近 1 天 **+25,460**(自 20261016 起算)
- 安装:npm 包 `rea-agents` 月下载 346,782
- 平台:WINDOWS / LINUX · 协议:MCP

## 能力要点

- 以 MCP 服务器接入本地 agent，并提供同功能 CLI
- 分析目标本地运行，结果包含证据与局限性
- 原生分析支持 Hopper/Ghidra/IDA/Kuna 作为 provider
- 可从录制会话构建本地 RL 环境

## 适用场景

- 让 agent 在无源码情况下解释某应用功能的实现方式并复刻
- 从 x86 指令恢复计算逻辑并与原编译产物比对验证
- 从 JavaScript/Electron 应用目录或 ASAR 提取模块与导入关系
- 为 agent 构建可练习任务的本地 RL 环境

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L8: ### One MCP for reverse engineering across binaries, applications, and runtime behavior.
> L49: REA connects your agent to tools for inspecting native binaries, JavaScript and Electron apps, .NET assemblies, and
> L154: Your agent uses REA through MCP to inspect a target and trace the relevant code.

## 星数曲线

```mermaid
xychart-beta
    title "morluto/rea 星数(近 26 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 365813 --> 500747
    line [418063, 377057, 443121, 449633, 452377, 454998, 457375, 459435, 461584, 464032, 466129, 468116, 469849, 471357, 472620, 473910, 475599, 478375, 479688, 481053, 482083, 483230, 484996, 486733, 488191, 489503]
```

2026-11-02 418,063 → 2026-12-05 489,503（+71,440）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `bef50a96e18d` · [字段定义](../../DATASET.md)*
