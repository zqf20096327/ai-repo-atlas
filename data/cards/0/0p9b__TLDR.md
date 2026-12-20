# 0p9b/TLDR

⭐ 22 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/0p9b/TLDR) · [官网](https://0p9b.github.io/TLDR/) · 个人维护

**让 AI 编码代理输出简洁结果优先回复的提示词与安装器**

提供一份 1,132 字节的系统提示词 TLDR.md，将 AI 编码代理的回复风格改为先给结论、少冗词，仅改变文风不改变工具、推理与安全行为。提供两条安装路径：install.sh 将提示词写入 8 个标准代理配置位置（备份原规则文件），bin/install.js 自动检测已安装代理并安装对应插件、hooks 与 skills。附带 /tldr 斜杠命令、evals 长度与正确性评测脚本及基准数据。面向使用 Claude Code、Cursor 等代理的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1,132 字节系统提示词，仅改变回复文风
- install.sh 写入 8 个标准代理路径并保留 .bak 备份
- Node 安装器自动检测代理并安装插件/hooks/skills
- evals 目录含回复长度与正确性评测

## 适用场景

- 为我的 Claude Code 配置全局简洁回复规则
- 给多个 AI 编码代理统一安装同套输出风格规则
- 评测提示词改动对回复长度与正确率的影响

## 场景标签

`提示工程` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L19: Terse, high-signal responses for AI coding agents — less filler, same accuracy on tools, code, and safety.
> L25: |**`TLDR.md` + `install.sh`**|Copies the system prompt (and `/tldr` command) into standard agent config locations|Q
> L82: Node ≥18. Auto-detects agents, installs the right plugin/extension/skills/hooks per agent.

## 星数曲线

```mermaid
xychart-beta
    title "0p9b/TLDR 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-21 22 → 2026-12-20 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `48a21a87a174` · [字段定义](../../DATASET.md)*
