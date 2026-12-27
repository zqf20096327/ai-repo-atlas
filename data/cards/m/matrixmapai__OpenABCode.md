# matrixmapai/OpenABCode

⭐ 493 · TypeScript · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/matrixmapai/OpenABCode) · [官网](https://openabcode.com) · 组织维护

**终端里的开源编码 Agent：按任务类型路由到合适模型**

OpenABCode 是面向终端的编码 Agent CLI，核心机制为 Route 路由：由分类器模型将开发任务分配到不同模型家族（Google 生态任务→Gemini、代码审查与测试→ChatGPT、其余→Claude），路由决策写入会话 JSONL 供审计，支持手动覆盖并记录为 veto 反馈。规则、关键词、文件扩展映射可在全局或项目级 settings.json 中自定义。提供容器化/沙箱方案（micro-VM、Docker、OpenShell）弥补其无内置权限系统的限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按任务类型自动路由：Gemini/ChatGPT/Claude 各司其职
- 路由决策存入会话 JSONL 可审计，手动覆盖记录为 veto 反馈
- Route 规则、关键词、扩展名映射支持全局/项目级自定义
- 供应链加固：依赖精确锁定、--ignore-scripts 安装、shrinkwrap 固定传递依赖

## 适用场景

- 在终端用自然语言驱动 AI 完成编码任务并按任务自动选模型
- 按项目需求自定义路由规则与默认模型家族
- 在无内置权限系统的情况下用容器/沙箱隔离运行编码 Agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **OpenABCode** is an open-source AI coding agent for the terminal that routes each task to the best-fit model, so yo
> L54: When Route is on, the footer shows the configured execution models, or `Route inactive` with the reason when Route 

## 星数曲线

```mermaid
xychart-beta
    title "matrixmapai/OpenABCode 星数(近 14 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 482 --> 497
    line [490, 492, 493, 494, 483, 484, 485, 486, 487, 488, 491, 496, 494, 493]
```

2026-12-10 490 → 2026-12-27 493（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `8d21ddf0ccc4` · [字段定义](../../DATASET.md)*
