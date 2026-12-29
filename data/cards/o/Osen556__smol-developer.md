# Osen556/smol-developer

⭐ 437 · Rust · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/Osen556/smol-developer) · [官网](https://osen556.github.io/smol-developer/) · 个人维护

**面向 Windows 开发者的本地项目脚手架生成 agent**

Smol Developer 是一个在 Windows 10/11 本地运行的编码 agent，用于生成项目脚手架与起始代码。核心机制为 plan-then-execute 两段式工作流：先根据提示生成文件计划供用户审阅与修改，再分批执行写入磁盘，并提供 diff 查看器、写入前确认步骤与导出功能。README 以一位后端承包商的访谈形式呈现典型使用流程；MIT 许可，另有在线参考页面。文档未给出具体安装命令与模型接入细节。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- plan-then-execute 工作流：先审阅文件计划再写入磁盘
- 分批执行生成结果并提供 diff 查看器
- 写入前确认步骤可暂停执行
- 本地运行，README 声明不依赖云

## 适用场景

- 为新服务仓库快速生成脚手架
- 搭建 CLI 工具的起始代码
- 动手精修前先起草项目骨架

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L1: Smol Developer - Local AI Project Scaffolding Agent for Windows 10/11
> L25: Most mornings start with a plan: I describe what I want built, Smol Developer writes out the file plan, and I read 

## 星数曲线

```mermaid
xychart-beta
    title "Osen556/smol-developer 星数(近 6 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 1 --> 476
    line [40, 185, 257, 368, 437, 437]
```

2026-12-24 40 → 2026-12-29 437（+397）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `e90de20c430a` · [字段定义](../../DATASET.md)*
