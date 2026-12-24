# melih-unsal/nightskill

⭐ 85 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/melih-unsal/nightskill) · [官网](https://melih-unsal.github.io/nightskill/) · 个人维护

**把无 API 的网页/桌面应用学习成经测试的 MCP 工具**

nightskill 通过沙箱中的 agent 探索网页或桌面应用（读取 accessibility 树或 DOM，必要时调用视觉模型），为其生成 MCP server 与 Agent Skills，工具带类型化参数，且仅在测试连续两次通过后才算验证通过，失败工具会被剔除并写入报告；应用变更后可用 heal 命令只重新学习损坏的工具。生成的工具本身不含模型，以普通文件形式可读。以 Python 包发布，需 Python 3.12+，无需 Docker；学习过程消耗时间与费用，每轮默认预算 0.50 美元。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 沙箱内自动探索应用并生成带类型化参数的 MCP 工具
- 工具需在应用新副本上连续两次测试通过才算验证
- heal 命令在应用变更后只重新学习损坏的工具
- --connect 支持 claude/codex/gemini/copilot 等客户端

## 适用场景

- 让编码 agent 通过工具调用操作无 API 的管理后台
- 为重复使用的桌面应用（如 GIMP）生成工具集
- 应用界面变更后自动修复已生成的工具

## 场景标签

`浏览器自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11: nightskill explores a web or desktop app, even one with no API, and writes an MCP server for it: tools such as "add
> L76: 4. **Use, and repair.** The tools are a normal MCP server. When the app changes, `nightskill heal` finds the broken
> L12: customer" or "export the image", each tested on the real app. Claude Code, Codex, Gemini CLI or any MCP client then

## 星数曲线

```mermaid
xychart-beta
    title "melih-unsal/nightskill 星数(近 7 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 32 --> 83
    line [36, 43, 49, 56, 62, 71, 79]
```

2026-12-18 36 → 2026-12-24 79（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `842a7525c694` · [字段定义](../../DATASET.md)*
