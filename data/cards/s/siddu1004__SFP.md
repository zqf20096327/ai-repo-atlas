# siddu1004/SFP

⭐ 59 · Python · MIT · 推送 2026-11-26 · [GitHub](https://github.com/siddu1004/SFP) · [官网](https://www.npmjs.com/package/sfp-hive) · 个人维护

**为 AI 编码工具按需挑选 1-3 个技能的本地技能路由器**

SFP 维护 1,065 个 SKILL.md 格式技能（24 类别、121 bundles），读取用户任务与项目文件（package.json、Cargo.toml 等），经五个读取器与选择器返回 1-3 个匹配技能、40 个备选清单或'无技能'判定，以降低技能占用上下文。可选接入本地意义模型（bge-m3）与聊天模型，支持从研究论文起草技能并经用户审批入库。通过 npx 安装，兼容 20 种 AI 编码工具及 MCP。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1,065 技能、24 类别、121 bundles 的本地技能库
- 读取任务与项目配置文件，按项目选择技能
- 五个读取器聚合打分，输出 1-3 技能与 40 备选地图
- 可选本地模型（Ollama/LM Studio/llama.cpp/Jan/vLLM）与从论文起草技能

## 适用场景

- 让 Claude Code/Cursor 只加载当前任务相关技能以节省上下文
- 按项目技术栈自动切换测试/审查类技能
- 从 arXiv 等研究库生成并审批自定义技能

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L26: AI coding tools like Claude Code, Cursor and Copilot do better work when they are given **skills**: short written g
> L28: **SFP is a librarian for your AI.** It curates 1065 skills across 24 categories and **121 bundles** (every skill be
> L87: |**MCP**|A standard way for AI tools to use outside helpers. SFP can run as one|

## 星数曲线

```mermaid
xychart-beta
    title "siddu1004/SFP 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-30", "2026-12-31"]
    y-axis "stars" 1 --> 66
    line [6, 37, 51, 54, 56, 60, 61, 60, 61, 60, 59, 59]
```

2026-12-02 6 → 2026-12-31 59（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `4a80c24d4ee0` · [字段定义](../../DATASET.md)*
