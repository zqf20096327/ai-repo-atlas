# Culmjs/core

⭐ 7 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Culmjs/core) · [官网](https://culm.dev) · 个人维护

**供 AI agent 构建网站的 JavaScript 框架：站点即 JSON**

Culm 是一个面向 agent 构建网站的 JavaScript 框架：站点表现为一份版本化的 JSON 文档，agent 通过 MCP 工具（describe/write/find/measure/render/build）提交变更，每次写入最多 32 个有序编辑；违反规则的修改会被拒绝并给出原因。编译器输出静态 HTML 与 CSS，页面无需框架运行时与 hydration。`culm check` 在 Chrome 中以桌面与手机宽度加载页面并报告布局问题。要求 Node.js 22.18+，各包均为 Beta 状态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 站点为版本化 JSON 文档，agent 编辑数据而非代码，违规变更被拒绝
- 通过 MCP 提供六种工具供 agent 读写与构建站点
- 编译为静态 HTML/CSS，实测站点脚本中位数 581 B
- culm check 在 Chrome 桌面与手机宽度下检测布局问题

## 适用场景

- 让 coding agent 按需求简报生成并维护静态网站
- 对 agent 提交的站点修改做规则校验与布局检查
- 以 MCP 接入方式将站点构建纳入 agent 工作流

## 场景标签

 · 领域:开发者工具/Web 框架

## 证据(README 行号)

> L3:  The JavaScript framework for websites that an agent builds.
> L35: - **Agents already know how to talk to it.** `culm mcp` serves the site over MCP: `describe`, `write`, `find`, `mea

## 星数曲线

```mermaid
xychart-beta
    title "Culmjs/core 星数(近 4 点)"
    x-axis ["2026-12-17", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-17 3 → 2027-01-02 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `8b124c85fd24` · [字段定义](../../DATASET.md)*
