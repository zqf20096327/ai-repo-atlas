# testomatio/explorbot

⭐ 121 · TypeScript · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/testomatio/explorbot) · [官网](https://testomat.ai/explorbot/) · 组织维护

**对 Web 应用做探索式测试的 AI Agent 工具**

面向 Web 应用的探索式测试 Agent：用户给出目标与 URL 后，多 Agent 协作完成研究、计划、执行、验证、保留五个环节，自动驱动浏览器点击填表并发现缺陷，无需编写测试脚本。每次运行产出可提交的 Playwright/CodeceptJS 测试、HTML/Markdown 报告与录屏，可运行在 CI 中且全程本地执行。要求 Node.js 24+ 或 Bun、AI provider API key 与现代终端，不支持聊天订阅授权，MCP 尚未提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 Agent 分工的探索式测试流程（研究→计划→执行→验证→保留）
- 产出 Playwright/CodeceptJS 可运行测试、HTML/Markdown 报告与录屏
- 通过 Vercel AI SDK 接入多家 AI provider，凭 API key 按量计费
- 支持 REST API 测试与纯环境变量配置运行

## 适用场景

- 对无脚本覆盖的新功能自动生成并执行基础测试用例
- 在 CI 中与单元/E2E 测试并行的探索式测试层
- 为 MVP 和原型做快速测试
- 对 Web 应用做持续的错误挖掘（monkey-testing）

## 场景标签

`多智能体` `浏览器自动化` `代码生成` · 领域:Agent 开发

## 证据(README 行号)

> L7: Explorbot is an AI agent that investigates your product like your most relentless QA engineer — clicking around, fil
> L95: - An **AI provider key** — OpenRouter recommended; Groq, Cerebras, OpenAI, Anthropic, and others via the Vercel AI 
> L41: Give Explorbot a goal and a URL. A crew of agents takes it from there — no scripts, no human in the loop.

## 星数曲线

```mermaid
xychart-beta
    title "testomatio/explorbot 星数(近 12 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-28", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 105 --> 120
    line [106, 107, 108, 109, 111, 112, 113, 115, 116, 117, 119, 119]
```

2026-11-19 106 → 2026-12-18 119（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `69a5e175b3ef` · [字段定义](../../DATASET.md)*
