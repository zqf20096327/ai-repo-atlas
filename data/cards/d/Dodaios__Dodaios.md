# Dodaios/Dodaios

⭐ 501 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/Dodaios/Dodaios) · [官网](https://dodaios.ai) · 组织维护

**本地开源桌面助手，统一编排 10 种编程 agent 的对话与任务**

面向 Windows/macOS/Linux 的开源桌面应用：用户通过语音或聊天与 agent 对话，agent 记录项目决策并在后续话题中召回，向多个编码 CLI agent 发送任务简报并回收结果；提供并排对比线程的 Agentic IDE 界面，检查 diff、运行测试、扫描被削弱的检查项并结合 GitHub checks 给出验证结论；对话历史存储在本机。使用前需在首次运行设置中连接模型，部分 agent 默认拥有完全访问权限。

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

- 支持语音与聊天输入，跨话题召回早前的消息、任务与结果
- 向多个编码 agent 分别发送简报并可并行分派独立任务
- 扫描 diff 中被削弱的检查项，结合 GitHub checks 产出验证结论
- 对话历史仅存本机，支持本地模型

## 适用场景

- 让 AI 记住项目决策并在改动评审时据此检查代码
- 并排运行多个编码 agent 的任务线程并审查 diff 与测试
- 通过手机跟随 agent 工作进度

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L19: Dodaios is an open-source desktop app for Windows, macOS and Linux. You choose the model and connect the coding too
> L35: 3. **For coding tasks**, sign in to a supported coding CLI and open a trusted repository with its test dependencies
> L73: ## Coding agent orchestrator

## 星数曲线

```mermaid
xychart-beta
    title "Dodaios/Dodaios 星数(近 24 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 444 --> 506
    line [449, 453, 455, 459, 460, 462, 465, 469, 473, 475, 477, 480, 482, 483, 485, 488, 489, 491, 493, 495, 497, 498, 500, 501]
```

2026-11-22 449 → 2026-12-24 501（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `83d3f6435440` · [字段定义](../../DATASET.md)*
