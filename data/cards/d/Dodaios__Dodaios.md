# Dodaios/Dodaios

⭐ 497 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/Dodaios/Dodaios) · [官网](https://dodaios.ai) · 组织维护

**面向开发者的本地编码 Agent 编排器与桌面 IDE**

Dodaios 是一个本地开源桌面应用，把粗略想法、杂乱提示和语音笔记整理为针对每个编码 Agent 的独立任务简报，从一个聊天窗口并行运行多个编码 CLI，并把测试结果汇总回聊天。机制包括：先查找相关文件与测试命令、核对测试通过后才关闭检查、扫描 diff 中被弱化的检查项、查询 GitHub checks；编辑后测试失败会保持检查开放。支持本地模型、手机配对查看、headless 服务器部署与插件扩展。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个聊天窗口编排最多 10 个编码 Agent，各自获得独立简报
- 验证机制：测试通过后才关闭检查，扫描 diff 弱化项并查询 GitHub checks
- 语音输入启动任务，手机配对查看进度
- 支持本地模型与本地数据运行

## 适用场景

- 并行运行两个编码 Agent 分别做代码审查与测试补例
- 通过语音或草稿想法生成结构化任务简报驱动编码 CLI
- 在服务器上以 headless 模式运行 Agent 编排

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L8: **Dodaios translates your ideas into better prompts for coding agents.** Turn rough ideas, messy prompts and voice n
> L55: 2. **Connect a coding agent.** Install a supported coding CLI on the same computer and sign in. One CLI can run bot
> L102: Your choice of model and coding agent affects what leaves your computer. Enter credentials in **API Keys & Provide

## 星数曲线

```mermaid
xychart-beta
    title "Dodaios/Dodaios 星数(近 25 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 414 --> 504
    line [421, 437, 445, 449, 453, 455, 459, 460, 462, 465, 469, 473, 475, 477, 480, 482, 483, 485, 488, 489, 491, 493, 495, 497, 497]
```

2026-11-19 421 → 2026-12-21 497（+76）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `72d3478f970f` · [字段定义](../../DATASET.md)*
