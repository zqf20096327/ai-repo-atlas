# atagon-GmbH/kogiqa-mcp

⭐ 87 · JavaScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/atagon-GmbH/kogiqa-mcp) · [官网](https://www.npmjs.com/package/kogiqa-mcp) · 组织维护

**给编码 agent 提供浏览器能力的 MCP 服务器**

kogiQA MCP 服务器通过 npm 发布，为 MCP 客户端中的编码 agent 接入浏览器：agent 用自然语言描述页面元素（如 "the search button"），由 kogiQA 浏览器控制算法按语义定位元素，无需维护 CSS 选择器、截图或视觉模型。用途包括调试样式问题、收集并修复 console 错误、为应用生成文档、编写端到端测试与探索性测试、性能追踪（FCP/LCP）。要求 Node.js 20 及以上与某个 MCP 客户端。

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

- 按语义定位页面元素，无需选择器与视觉模型
- 提供 Claude Code / VS Code / Cursor 等多种 MCP 客户端安装方式
- 支持性能追踪并导出 traceEvents JSON 到 Chrome DevTools

## 适用场景

- 让 agent 自动定位并修复页面的样式溢出问题
- 自动收集各页面 console 错误并在源码中修复
- 为注册流程自动生成 Cypress 端到端测试
- 让 agent 做探索性测试并报告异常行为

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: An MCP server that gives your coding agent a browser through kogiQA.
> L122: - VS Code, Cursor, Windsurf, Claude Desktop, Goose, Junie, or another MCP client

## 星数曲线

```mermaid
xychart-beta
    title "atagon-GmbH/kogiqa-mcp 星数(近 5 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-21", "2026-12-14", "2026-12-17"]
    y-axis "stars" 85 --> 89
    line [88, 87, 86, 87, 87]
```

2026-11-18 88 → 2026-12-17 87（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `5edd145e1c4e` · [字段定义](../../DATASET.md)*
