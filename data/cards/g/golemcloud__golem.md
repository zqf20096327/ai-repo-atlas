# golemcloud/golem

⭐ 1,538 · Rust · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/golemcloud/golem) · [官网](https://golem.cloud/) · 组织维护

**托管应用与 AI agent 的持久执行云：中断恢复+权限强制**

面向应用、服务与 AI agent 的应用云：以 durable actor 和函数为构建单元，运行于轻量 WebAssembly VM，服务器故障时基于已记录结果恢复中断的工作流；权限由用户设定、运行时强制执行，可限制 AI 生成代码的能力（如只读文件、禁止外发 HTTP）。空闲 actor 释放算力但保留状态，可缩容到零。本地运行 CLI（golem server run），支持 TypeScript、Rust、Scala、MoonBit、Go 等语言，另有托管云服务（Developer Preview）。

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

- durable actor 模型：中断后基于记录结果恢复执行
- 运行时强制权限，可约束 AI 生成代码的网络与文件访问
- 空闲 actor 释放算力并保留状态，小应用可省去独立数据库
- 多语言 SDK：TypeScript/Rust/Scala/MoonBit/Go

## 适用场景

- 部署需要长时间等待人工审批的 AI 工作流
- 托管 AI 参与编写、需权限隔离的代码
- 构建故障后可自动恢复的后端服务与临时应用

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Golem is an application cloud for apps, services and AI agents.** Build with durable actors and functions. Golem r
> L11: - **Control what code can do.** Give an AI-written importer read access to a bank statement and deny outbound HTTP.
> L44: Run Golem locally, host it yourself or try Golem Cloud, the managed service in Developer Preview.

## 星数曲线

```mermaid
xychart-beta
    title "golemcloud/golem 星数(近 22 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1504 --> 1541
    line [1507, 1510, 1511, 1514, 1516, 1517, 1518, 1520, 1521, 1519, 1521, 1524, 1525, 1527, 1528, 1531, 1533, 1534, 1536, 1537, 1538, 1538]
```

2026-11-24 1,507 → 2026-12-24 1,538（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `eb9773d96cca` · [字段定义](../../DATASET.md)*
