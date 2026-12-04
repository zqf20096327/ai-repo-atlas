# morluto/rea

⭐ 488,191 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/morluto/rea) · [官网](https://rea.tools) · 组织维护 · 中文 README

**连接 agent 的逆向工程 MCP：分析二进制、应用与运行时行为**

REA 通过 MCP 服务器将用户的 agent 接入一组逆向分析工具，可检查原生二进制、JavaScript/Electron 应用、.NET 程序集、Android 应用、网站与录制的运行时/网络活动，返回伪代码、汇编、模块关系及证据与局限说明；同一套工具也可在终端以 CLI 使用。分析在本地运行，原生深度分析依赖 Hopper/Ghidra/IDA/Kuna 之一，静态 JS/.NET 分析无需此类引擎。MIT 许可，Node.js/npm 环境通过 npx setup 注册到 agent。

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

- MCP 服务器形式接入任意支持本地 MCP 的 agent
- 覆盖原生二进制、JS/Electron、.NET、Android、固件等目标
- 原生分析返回伪代码与汇编，附证据与局限说明
- 可从录制的 web 会话或 Linux 桌面应用构建 RL 环境

## 适用场景

- 让 agent 调查某个应用的功能实现并复刻到自己的项目
- 从 x86 指令恢复计算函数并与原字节码验证
- 追踪 Electron 应用的 IPC/preload 数据流
- 为 agent 练习任务构建本地 RL 环境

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
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 365944 --> 499304
    line [414846, 418063, 377057, 443121, 449633, 452377, 454998, 457375, 459435, 461584, 464032, 466129, 468116, 469849, 471357, 472620, 473910, 475599, 478375, 479688, 481053, 482083, 483230, 484996, 486733, 488191]
```

2026-11-01 414,846 → 2026-12-04 488,191（+73,345）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `e09a4a73f5f0` · [字段定义](../../DATASET.md)*
