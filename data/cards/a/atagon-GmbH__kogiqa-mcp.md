# atagon-GmbH/kogiqa-mcp

⭐ 86 · JavaScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/atagon-GmbH/kogiqa-mcp) · [官网](https://www.npmjs.com/package/kogiqa-mcp) · 组织维护

**给编程 agent 提供浏览器控制能力的 MCP 服务器**

kogiQA MCP 服务器通过 MCP 协议为编码 agent 提供浏览器操作能力：agent 用自然语言描述页面元素，由内置的 kogiQA 元素解析算法在页面上定位，无需维护 CSS 选择器，也不依赖截图或视觉模型。可用于调试样式问题、收集并修复 console 错误、生成端到端测试（Cypress）、绘制应用页面结构文档、性能追踪（FCP/LCP）与探索性测试。以 npm 包发布，通过 npx 运行，支持 Claude Code、VS Code、Cursor 等 MCP 客户端。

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

- 自然语言元素定位算法，agent 无需维护选择器
- 无需截图或视觉模型，以纯语言方式操作网页
- 支持生成 Cypress 端到端测试与性能追踪（FCP/LCP）
- npm 包一键安装，适配多种 MCP 客户端

## 适用场景

- 让 agent 自动调试页面的样式与 console 错误
- 为 Web 应用自动生成端到端测试
- 自动遍历站点并生成页面功能文档
- 对本地开发中的 Web 应用做探索性测试

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: An MCP server that gives your coding agent a browser through kogiQA.
> L8: Agents can work with web pages in plain language, without screenshots or a vision model.
> L121: - VS Code, Cursor, Windsurf, Claude Desktop, Goose, Junie, or another MCP client

## 星数曲线

```mermaid
xychart-beta
    title "atagon-GmbH/kogiqa-mcp 星数(近 5 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-20", "2026-11-21", "2026-12-05"]
    y-axis "stars" 85 --> 92
    line [91, 88, 87, 86, 86]
```

2026-11-02 91 → 2026-12-05 86（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `3954f0639760` · [字段定义](../../DATASET.md)*
