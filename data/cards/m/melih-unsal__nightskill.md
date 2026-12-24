# melih-unsal/nightskill

⭐ 79 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/melih-unsal/nightskill) · [官网](https://melih-unsal.github.io/nightskill/) · 个人维护

**让 coding agent 把任意应用学成 MCP 工具与技能的 Python 工具**

nightskill 让 agent 在沙箱中探索一个 Web 或桌面应用（即使其无 API），自动为其生成一个 MCP server：带类型参数的工具、Agent Skills、测试与运行报告。工具本身不含模型，点击真实应用执行；每项工具需在新副本上连续两次测试通过才算验证，失败项被剔除并在报告中说明。支持 `heal` 修复应用变更后失效的工具，涉及发送/删除的调用需 `approve` 审批。提供 hub 与预算上限控制，学习成本按运行计。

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

- 无 API 的应用也可生成经测试的 MCP 工具与 Agent Skills
- 沙箱探索读取 accessibility tree/DOM，仅在必要时调用视觉模型
- 工具需测试连续两次通过才算验证，失败工具被剔除
- app 变更后 nightskill heal 定位失效工具并局部重学

## 适用场景

- 让 Claude Code/Codex 等编码 agent 直接操作无 API 的内部管理后台
- 把一次性完成的操作固化为可复用工具，替代逐次截图点击
- 为桌面应用（如 GIMP）批量生成带测试的工具集

## 场景标签

`Agent 框架` `GUI 自动化` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L11: nightskill explores a web or desktop app, even one with no API, and writes an MCP server for it: tools such as "add
> L74: 4. **Use, and repair.** The tools are a normal MCP server. When the app changes, `nightskill heal` finds the broken
> L90: Computer use, browser-use and Playwright MCP have a model decide the steps while the task runs. That is the better 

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `0a5427436151` · [字段定义](../../DATASET.md)*
