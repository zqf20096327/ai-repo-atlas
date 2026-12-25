# padmarajnidagundi/Playwright-AI-Agent-POM-MCP-Server

⭐ 40 · TypeScript · 推送 2026-12-21 · [GitHub](https://github.com/padmarajnidagundi/Playwright-AI-Agent-POM-MCP-Server) · 个人维护

**带 MCP 服务器的 POM 架构 Playwright 自动化测试框架**

基于 Playwright 与 Page Object Model 的自动化测试框架，覆盖 web、API、无障碍、安全、韧性与移动端测试场景。约定集中测试数据、Page Objects 与 spec 分层组织，提供 smoke/e2e/无障碍/安全/移动等分类目录与 npm 脚本入口。集成 MCP 服务器，向兼容的 AI agent 暴露运行测试、读取结果、分析失败、定位器修复提案等工具，并生成 ai-report.json 归一化报告；修复提案须经理审批流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务器暴露 run_tests/analyze_failures/propose_locator_repair 等 11 个工具
- POM 架构：测试数据、Page Objects、specs 分层与守护栏内的定位器修复
- CI 集成：格式化、单测、集成、冒烟检查与 secrets 扫描作为合并门禁
- 输出 ai-report.json、JUnit、HTML 报告与 trace 等多格式结果

## 适用场景

- 为 web 应用搭建带无障碍、安全、韧性检查的自动化测试体系
- 让 AI agent 通过 MCP 协议运行测试并分析失败原因
- 按 POM 约定组织团队 QA 测试代码并纳入 CI 门禁

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: A practical Playwright, Page Object Model (POM), and AI-agent testing framework for web, API, accessibility, securit
> L254: - **MCP server** lets compatible agents run tests and inspect results without bypassing framework guardrails.
> L297: The MCP server exposes tools for listing specs, running tests, reading results, analyzing failures, generating tes

## 星数曲线

```mermaid
xychart-beta
    title "padmarajnidagundi/Playwright-AI-Agent-POM-MCP-Server 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 39 --> 41
    line [40, 40]
```

2026-11-26 40 → 2026-12-25 40（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 low · 依据 README sha `6e25b35018d2` · [字段定义](../../DATASET.md)*
