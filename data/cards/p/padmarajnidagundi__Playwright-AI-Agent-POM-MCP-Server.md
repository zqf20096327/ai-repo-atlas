# padmarajnidagundi/Playwright-AI-Agent-POM-MCP-Server

⭐ 40 · TypeScript · 推送 2026-12-05 · [GitHub](https://github.com/padmarajnidagundi/Playwright-AI-Agent-POM-MCP-Server) · 个人维护

**基于 POM 的 Playwright 测试框架，经 MCP 服务器供 AI agent 运行与分析**

以 Playwright 为核心的 Web/API/移动测试框架，采用 Page Object Model 组织代码：selectors 与 UI 动作集中在 tests/pages，场景断言放在 spec，测试数据集中在 tests/data。提供 e2e、无障碍、契约、安全、移动、韧性等分类目录及对应 npm 脚本，CI 输出 HTML 报告、trace、JSON/JUnit 结果。AI 侧通过本地 MCP 服务器暴露 run_tests、analyze_failures、propose_locator_repair 等工具，供兼容 agent 在框架约束下运行测试、分析失败并提案定位器修复；运行需 Node.js 20+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务器暴露 11 个工具：运行测试、读取结果、失败分析、trace 摘要、定位器修复提案等
- Reporter 生成 AI 可读的 test-results/ai-report.json，含归一化状态与根因提示
- 按 QA 需求划分 tests/ 目录：e2e、无障碍、契约、安全、移动、网络韧性等
- 修复工具仅限 POM 范围，定位器变更经护栏审批后应用并复跑验证

## 适用场景

- 团队将 Web 应用按 POM 约定接入自动化回归测试
- AI agent 通过 MCP 工具代为运行测试套件并归因失败
- CI 中以格式化、类型检查与冒烟套件作为合并门槛

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L255: - **MCP server** lets compatible agents run tests and inspect results without bypassing framework guardrails.
> L298: The MCP server exposes tools for listing specs, running tests, reading results, analyzing failures, generating tes
> L303: npm run mcp:server

## 星数曲线

```mermaid
xychart-beta
    title "padmarajnidagundi/Playwright-AI-Agent-POM-MCP-Server 星数(近 3 点)"
    x-axis ["2026-11-07", "2026-11-10", "2026-12-07"]
    y-axis "stars" 38 --> 41
    line [39, 40, 40]
```

2026-11-07 39 → 2026-12-07 40（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `9cd875b60fd2` · [字段定义](../../DATASET.md)*
