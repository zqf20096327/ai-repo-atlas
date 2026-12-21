# padmarajnidagundi/Playwright-AI-Agent-POM-MCP-Server

⭐ 40 · TypeScript · 推送 2026-12-11 · [GitHub](https://github.com/padmarajnidagundi/Playwright-AI-Agent-POM-MCP-Server) · 个人维护

**基于 POM 的 Playwright 测试框架，带 MCP Server 供 AI agent 调用**

一个将 Playwright、Page Object Model（POM）架构与 MCP Server 结合的 Web/API/无障碍/安全/韧性/移动端自动化测试框架。测试按 e2e、accessibility、contract-tests、security-tests 等目录分类组织；Reporter 生成 AI 可读的 ai-report.json 归一化失败报告；MCP server 暴露 run_tests、analyze_failures、propose_locator_repair 等 11 个工具，让兼容 agent 在 POM 护栏内运行测试、分析失败并提案定位器修复。要求 Node.js 20+，通过 npm 安装运行。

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

- MCP server 提供 11 个工具：运行测试、分析失败、追踪摘要、定位器修复提案等
- 修复工具限定为 POM-only，定位器变更经护栏审批后应用
- 生成归一化的 ai-report.json 失败报告，含根因提示
- 测试分类覆盖 e2e、无障碍、API 契约、安全、移动端、网络韧性等

## 适用场景

- 让 AI agent 通过 MCP 协议运行和分析 Playwright 测试套件
- 以 POM 架构组织团队 Web 应用自动化测试并接入 CI 质量门禁
- AI 辅助的测试失败分诊与定位器自愈修复

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: A practical Playwright, Page Object Model (POM), and AI-agent testing framework for web, API, accessibility, securit
> L298: The MCP server exposes tools for listing specs, running tests, reading results, analyzing failures, generating tes
> L306: The server exposes these MCP tools:

## 星数曲线

```mermaid
xychart-beta
    title "padmarajnidagundi/Playwright-AI-Agent-POM-MCP-Server 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 39 --> 41
    line [40, 40]
```

2026-11-22 40 → 2026-12-21 40（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `c8e2242d30d2` · [字段定义](../../DATASET.md)*
