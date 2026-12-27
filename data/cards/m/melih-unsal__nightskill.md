# melih-unsal/nightskill

⭐ 87 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/melih-unsal/nightskill) · [官网](https://nightskill.web.app/) · 个人维护

**把对网页/桌面应用的一次演示固化为可复用 MCP 工具与技能**

命令行与应用形式的自动化工具：agent 或用户在网页/桌面应用中完成一次操作后，nightskill 将其学习为带类型参数的 MCP 工具、Agent Skills 与可重复执行的命令，每个工具须在应用副本上连续两次测试通过才算验证。后续运行不调用模型，可按 CSV/Excel 逐行执行；支持生成可分享链接、应用变更后用 heal 修复失效工具。面向重复操作同一批网站/应用的用户与使用 Claude Code、Codex 等 MCP 客户端的开发者。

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

- 一次演示生成经测试验证的 MCP 工具与技能，重复运行无需模型
- 支持按 CSV/Excel 逐行批量执行，带断点去重防重复录入
- nightskill heal 在应用变更后定位并重新学习失效工具
- job share 生成自包含链接，接收方无需 API key 或 Claude 即可运行

## 适用场景

- 把每天在后台管理系统里重复录入的流程固化成一条命令
- 让 Claude Code 通过一次工具调用替代逐屏截图点击
- 把学到的操作以链接形式发给同事在干净环境运行
- 为无 API 的桌面应用（如 GIMP）生成可被 agent 调用的工具

## 场景标签

`浏览器自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L30: **Your AI does the job once. After that, it's one command, no model, $0.** This is the command line tool that the a
> L77: nightskill explores a web or desktop app, even one with no API, and writes an MCP server for it: tools such as "add
> L161: 4. **Use, and repair.** The tools are a normal MCP server. When the app changes, `nightskill heal` finds the broke

## 星数曲线

```mermaid
xychart-beta
    title "melih-unsal/nightskill 星数(近 10 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 31 --> 91
    line [36, 43, 49, 56, 62, 71, 79, 85, 86, 86]
```

2026-12-18 36 → 2026-12-27 86（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `dcf5fba512e7` · [字段定义](../../DATASET.md)*
