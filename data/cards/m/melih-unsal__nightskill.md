# melih-unsal/nightskill

⭐ 71 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/melih-unsal/nightskill) · [官网](https://melih-unsal.github.io/nightskill/) · 个人维护

**把任意网页/桌面应用学习成带测试的 MCP 工具供编码 Agent 调用**

nightskill 在沙箱中探索一个 Web 或桌面应用，为其生成 MCP 服务器与 Agent Skills；工具只有在新副本上测试连续两次通过后才会交付，其余列入报告并给出原因。生成的工具可被 Claude Code、Codex、Gemini CLI 等任何 MCP 客户端调用，替代截图循环式的 computer use。Agent 读取无障碍树而非截图，支持危险操作审批（nightskill approve）与调用日志（nightskill audit），无需 Docker，学习一次后已学应用自动更新。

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

- 沙箱自动学习应用并生成 MCP 服务器与 Agent Skills
- 工具须在新副本上测试连续两次通过才交付
- 读取无障碍树而非截图，每次运行受预算限制
- 危险操作需 nightskill approve 审批并全量记录审计日志

## 适用场景

- 让 Claude Code 用一次工具调用操作 GIMP 等 GUI 程序
- 把无 API 的内部后台系统变成 Agent 可用的工具
- 替代截图点击循环，降低 computer use 的时间与成本

## 场景标签

`浏览器自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L38: nightskill explores a web or desktop app in a sandbox and writes an MCP server and Agent Skills for it. A tool
> L39: ships only when its test passed twice on a fresh copy of the app. Claude Code, Codex, Gemini CLI or any MCP client
> L70: nightskill init                                            # pick a model provider, check the key

## 星数曲线

```mermaid
xychart-beta
    title "melih-unsal/nightskill 星数(近 6 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 33 --> 74
    line [36, 43, 49, 56, 62, 71]
```

2026-12-18 36 → 2026-12-23 71（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `e01c51a80029` · [字段定义](../../DATASET.md)*
