# pixelgood8656/devika

⭐ 436 · Rust · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/pixelgood8656/devika) · [官网](https://pixelgood8656.github.io/devika/) · 个人维护

**给 Windows 开发者的本地 AI 编码代理：规划并执行代码任务**

Devika 是运行于 Windows 10/11 的本地 AI 编码代理：用户以自然语言下达任务，其 planner 将任务拆解为可编辑的步骤计划，随后逐步写代码并在终端视图执行命令；支持步骤级确认与重跑、工作区上下文文件、任务日志与自动生成 commit message 的总结步骤。README 以一位后端承包商的八个月使用访谈形式呈现工作流，v1.0，MIT 许可，并提供在线参考页面。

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

- 自然语言任务拆解为编号步骤计划，可在执行前编辑或删除步骤
- 步骤级确认与单步内联修改提示后重跑
- 终端视图执行命令、编辑器视图查看 diff
- 任务日志与 summarise 步骤自动生成 commit message

## 适用场景

- 为服务脚手架搭建项目结构与健康检查路由
- 让代理处理功能实现的中段代码，自己逐步审查 diff
- 给既有仓库添加分页等局部功能，按步骤执行

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: Devika - Local AI Coding Agent on Windows 10/11
> L26: They start by typing the task in plain English, something like "add pagination to the shipments endpoint." Devika's

## 星数曲线

```mermaid
xychart-beta
    title "pixelgood8656/devika 星数(近 6 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 3 --> 475
    line [42, 179, 260, 369, 436, 436]
```

2026-12-24 42 → 2026-12-29 436（+394）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `7d1869ad1b4c` · [字段定义](../../DATASET.md)*
