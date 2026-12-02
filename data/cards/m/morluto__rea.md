# morluto/rea

⭐ 484,996 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/morluto/rea) · [官网](https://rea.tools) · 组织维护

**面向逆向工程场景的 MCP 服务器与 CLI：让 agent 检查二进制与应用**

REA 通过 MCP 将用户使用的 agent 连接到一组检查工具，可分析原生二进制、JavaScript/Electron 应用、.NET 程序集、网站、Android 应用与固件；分析在本地运行，结果附带证据与局限说明。原生反编译依赖已有的 Hopper/Ghidra/IDA/Kuna（setup 可经批准安装 Hopper），静态 JS/.NET 分析无需原生引擎。提供 CLI（npm 全局安装）与 agent 注册两种用法，并可从录制的会话构建 RL 环境。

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

- 单个 MCP 覆盖二进制、应用与运行时行为的逆向检查
- 分析在本地运行，结论附带证据与局限说明
- 原生分析返回伪代码与汇编，JS/Electron 分析恢复模块与依赖关系
- 支持从录制的 web 会话或 Linux 桌面应用构建 RL 环境

## 适用场景

- 让 agent 检查无源码的应用并解释某功能如何工作
- 从 x86 指令恢复算法并验证 C/C++ 重建版本
- 追踪 Electron 应用的 IPC/预加载流程
- 为 agent 练习任务构建本地 RL 环境

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L8: ### One MCP for reverse engineering across binaries, applications, and runtime behavior.
> L52: REA connects your agent to tools for inspecting native binaries, JavaScript and Electron apps, .NET assemblies, and
> L157: Your agent uses REA through MCP to inspect a target and trace the relevant code.

## 星数曲线

```mermaid
xychart-beta
    title "morluto/rea 星数(近 26 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02"]
    y-axis "stars" 366264 --> 495789
    line [406997, 411613, 414846, 418063, 377057, 443121, 449633, 452377, 454998, 457375, 459435, 461584, 464032, 466129, 468116, 469849, 471357, 472620, 473910, 475599, 478375, 479688, 481053, 482083, 483230, 484996]
```

2026-10-30 406,997 → 2026-12-02 484,996（+77,999）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `6b11e7536cc4` · [字段定义](../../DATASET.md)*
