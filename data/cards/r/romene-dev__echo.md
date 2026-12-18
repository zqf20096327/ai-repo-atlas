# romene-dev/echo

⭐ 49 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/romene-dev/echo) · [官网](https://x.com/Romene_x) · 个人维护

**为 AI 编码代理构建名人思维回声，审查代码与规划**

以 agent skill 形式分发的工具：指定一位工程师、设计师、运动员或创始人，代理研究其公开访谈、写作与决策，生成包含工作原则、提问方式与语言风格的「echo」档案（存为项目内 Markdown 文件夹）。随后可用该回声审查代码/设计、制定计划、进行对话，或将原则导出为 brief 写入 CLAUDE.md、AGENTS.md 供其他代理使用。通过 Claude Code 的 plugin 命令、git clone 加安装脚本或 skill installer 安装，要求 Python 3.10+。真实人物回声为基于公开资料的 AI 模拟，音视频仅支持字幕/转录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每条原则带日期来源链接，回声存为项目内纯 Markdown 文件
- 支持审查代码/设计、制定计划、多回声对比（panel）等指令
- 原则可导出为 brief 移植到任意其他代理或工作流
- 支持自定义虚构角色与回声库管理（列表/删除/恢复）

## 适用场景

- 让某位风格鲜明的工程师回声审查我的 pull request 并指出具体修改
- 在写计划或重构方案前，问某个创始人会如何规划这件事
- 把名人的工作原则导出为 brief，放入 CLAUDE.md 给团队代理使用

## 场景标签

`提示工程` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L8: **Echo puts the thinking of the people you admire to work on your own tasks.** Name a great engineer, designer, athl
> L16: It runs inside your AI coding agent, right where you code, plan and research. You can also invent your own characte

## 星数曲线

```mermaid
xychart-beta
    title "romene-dev/echo 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 0 --> 53
    line [4, 16, 24, 26, 39, 44, 45, 46, 47, 48, 49]
```

2026-12-02 4 → 2026-12-18 49（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `5d017872cba9` · [字段定义](../../DATASET.md)*
