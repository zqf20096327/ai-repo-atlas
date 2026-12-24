# Nomad183/Ai-Manus

⭐ 53 · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/Nomad183/Ai-Manus) · 个人维护

**沙盒中自主执行代码与浏览器的通用个人 AI Agent**

通用 AI Agent 系统：除问答外，可在沙盒环境中自行编写并执行脚本、控制浏览器打开页面、填写表单并采集信息，以多步骤方式完成用户描述的任务。跨会话记住工作流模式以便复用，面向家庭、学习与轻量办公场景，定位为轻量助手而非企业级平台。README 未给出具体安装命令或部署方式，仅提供系统兼容性要求（64 位系统、双核 CPU、4 GB 起步内存）与分步使用流程（准备、配置、测试、细化、应用、维护）。采用 Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自主代码执行：agent 自行运行脚本完成任务
- 浏览器控制：自动导航、填表、采集信息
- 脚本与浏览器动作可串联为同一任务流程
- 跨会话记住工作流模式并重复应用

## 适用场景

- 收集学习资料、运行小脚本并整理笔记
- 批量从多个网页标签收集信息并生成小结
- 替我处理重复性的表单填写与信息核对
- 快速跑实验对比结果而不必每次搭环境

## 场景标签

`AI 助手` `浏览器自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L9: Manus is an autonomous AI agent designed to run code and control a browser on your behalf. Instead of only answering
> L17: - **Autonomous code execution:** the agent runs code on its own to complete tasks.
> L43: |**Memory (RAM)**|4 GB|8 GB or more for heavy autonomous tasks|

## 星数曲线

```mermaid
xychart-beta
    title "Nomad183/Ai-Manus 星数(近 4 点)"
    x-axis ["2026-12-17", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 7 --> 57
    line [11, 45, 52, 53]
```

2026-12-17 11 → 2026-12-24 53（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `e007a3fc06ce` · [字段定义](../../DATASET.md)*
