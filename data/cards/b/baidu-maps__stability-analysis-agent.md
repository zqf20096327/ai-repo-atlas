# baidu-maps/stability-analysis-agent

⭐ 53 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/baidu-maps/stability-analysis-agent) · 组织维护 · 中文 README

**App 稳定性问题的日志分析与自动修复 Coding Agent**

面向 App 稳定性工程的开源 Coding Agent：读取 Crash、ANR、OOM 等事故日志，完成日志解析、堆栈符号化、证据链构建与根因定位，并生成代码修复提案，经权限约束、隔离工作区和验证后写入源码。完整分析走多轮上下文调查循环，带轮次、模型调用与时间预算；按问题特征派出日志、代码、线程、知识、复核等子 Agent，各提交结构化报告。通过规则与向量数据库沉淀历史案例供检索。以 PyPI 包分发，提供 CLI、Daemon 与 Web 界面，内置 Demo。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 Crash/ANR/OOM 日志构建证据链并定位三级根因，输出结构化最终报告
- 修复提案与真正改码分离，改码受权限、隔离工作区和验证约束
- 多轮有界调查循环：证据不足继续取上下文，证据足够或预算用尽停止
- 内置 Crash 分析链路覆盖 iOS、macOS、Android、鸿蒙、Linux、Windows

## 适用场景

- 拿到崩溃日志和符号库后自动完成根因分析与源码修复
- 把稳定性事故报告沉淀为可检索的历史案例库
- 接入团队流程衔接自动测试验证与 Bug 管理平台

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **一个面向 App 稳定性工程的开源 Coding Agent。** 它把 Crash、ANR、OOM 等事故材料变成可审查的根因分析和代码修复。完整分析默认按多轮调查进行：证据不够就继续取上下文，证据够了或预算用尽就停。需要时再
> L166: 当前内置 Crash 分析链路覆盖 iOS、macOS、Android、鸿蒙、Linux 和 Windows，统一完成日志解析、堆栈符号化、证据分析、源码上下文提取和 AI 修复。不同平台通过对应的日志解析器、符号化工具和 Wo

## 星数曲线

```mermaid
xychart-beta
    title "baidu-maps/stability-analysis-agent 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-23"]
    y-axis "stars" 51 --> 54
    line [52, 53, 53]
```

2026-11-24 52 → 2026-12-23 53（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `7eb3e5fb727f` · [字段定义](../../DATASET.md)*
