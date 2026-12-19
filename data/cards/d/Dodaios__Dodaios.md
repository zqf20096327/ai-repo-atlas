# Dodaios/Dodaios

⭐ 495 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/Dodaios/Dodaios) · [官网](https://dodaios.ai) · 组织维护

**本地桌面助手：编排多个编码 agent，把想法转成提示词**

面向开发者的本地开源桌面应用与 Agentic IDE：把粗略想法、草稿提示词和语音笔记转换为面向编码 agent 的提示词，并在统一聊天中编排最多 10 个编码 CLI，给每个 agent 单独任务简报并汇总结果。关键机制包括：测试通过后若代码再被改动则保持校验开启直至复测通过、扫描 diff 检测被弱化的检查、查询 GitHub checks；本地测试不完整时标记 unverified。支持本地模型、配对手机查看线程、headless 部署、插件与技能扩展。安装脚本要求可读取后再运行，部分 agent 默认拥有完全访问权限。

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

- 统一聊天中编排多个编码 agent 并汇总各自结果
- 测试复核机制：改动后自动保持校验开启并支持重跑
- 语音发起任务、配对手机跟进线程
- 支持本地模型与 headless 服务器部署

## 适用场景

- 用多个编码 agent 并行做代码评审与修复
- 把语音笔记或草稿提示词转成专业提示词
- 在服务器上以 headless 方式运行 agent 工作流

## 场景标签

`编码 Agent` `代码审查` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L8: **Dodaios translates your ideas into better prompts for coding agents.** Turn your rough ideas, messy prompts, and v
> L55: 2. **Connect a coding agent.** Install a supported coding CLI on the same computer and sign in. One CLI can run bot

## 星数曲线

```mermaid
xychart-beta
    title "Dodaios/Dodaios 星数(近 25 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19"]
    y-axis "stars" 379 --> 505
    line [389, 404, 421, 437, 445, 449, 453, 455, 459, 460, 462, 465, 469, 473, 475, 477, 480, 482, 483, 485, 488, 489, 491, 493, 495]
```

2026-11-17 389 → 2026-12-19 495（+106）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e1fc854a242c` · [字段定义](../../DATASET.md)*
