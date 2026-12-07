# morluto/rea

⭐ 491,339 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/morluto/rea) · [官网](https://rea.tools) · 组织维护 · 中文 README

**让编码 agent 逆向分析应用与二进制并重建功能的工具集**

REA 将用户的编码 agent 连接到一套逆向工程工具，可检查原生二进制、JavaScript/Electron 应用、.NET 程序集、网站、Android 应用与固件，向 agent 返回代码证据与结论的局限说明；agent 可据此解释功能原理或在用户项目中重建该功能。分析在本地运行，经 MCP 接入 agent，也提供独立命令行工具执行同样步骤；原生反编译可选 Hopper/Ghidra/IDA 等提供方。以 MIT 许可发布，安装经 npx rea-agents setup。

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

- 通过 MCP 将编码 agent 接入逆向分析工具链
- 覆盖原生二进制、JS/Electron、.NET、Android、固件等目标
- 本地运行分析，结果附带证据与未知项说明
- 提供独立 CLI（如 analyze-javascript-application 命令）

## 适用场景

- 让 agent 分析竞品或开源软件的功能实现并给出证据
- 从无源码的应用中还原某项逻辑并重建到自己的项目
- CTF 中定位 flag 校验逻辑并求解
- 为 agent 构建可练习与验证结果的本地环境

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L30: REA connects your agent to tools for inspecting native binaries, JavaScript and
> L61: Setup works with the supported agents;
> L135: Agents connect to REA through MCP, and the command-line tool runs the same steps.

## 星数曲线

```mermaid
xychart-beta
    title "morluto/rea 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 365629 --> 502767
    line [377057, 443121, 449633, 452377, 454998, 457375, 459435, 461584, 464032, 466129, 468116, 469849, 471357, 472620, 473910, 475599, 478375, 479688, 481053, 482083, 483230, 484996, 486733, 488191, 489503, 490422, 491339]
```

2026-11-07 377,057 → 2026-12-07 491,339（+114,282）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `7beee437a4d7` · [字段定义](../../DATASET.md)*
