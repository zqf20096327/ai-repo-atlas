# testomatio/explorbot

⭐ 127 · TypeScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/testomatio/explorbot) · [官网](https://testomat.ai/explorbot/) · 组织维护

**面向 QA 的探索式浏览器测试 AI Agent**

Explorbot 是面向 Web 应用的探索式测试 Agent：给定目标与 URL 后按 research→plan→execute→verify→keep 流程自主点击、填表、发现缺陷，并将通过流程保存为 Playwright/CodeceptJS 测试，输出 HTML/Markdown 报告与录屏。多 Agent 分工（低价模型执行操作、高智能模型决策）以控制成本。运行在本地，配合 CI 使用，不替代既有回归测试套件。需 Node.js 24+ 与 AI 提供商 API key，不支持聊天订阅直接使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 Agent 分工：低价执行者+智能决策者，全程本地运行
- 探索流程保存为可提交的 Playwright/CodeceptJS 测试
- 通过纯文本知识/规则/经验积累指导后续测试
- 支持 REST API 测试（含无 OpenAPI 规范的场景）

## 适用场景

- 对 CRUD 为主的 Web 应用做自主探索式测试
- 为 MVP/原型做快速测试
- 为无脚本覆盖的新功能生成基础测试用例
- 在 CI 中补充单元与端到端测试之外的探索层

## 场景标签

`多智能体` `浏览器自动化` `代码生成` · 领域:Agent 开发

## 证据(README 行号)

> L7: Explorbot is an AI agent that investigates your product like your most relentless QA engineer — clicking around, fil
> L41: Give Explorbot a goal and a URL. A crew of agents takes it from there — no scripts, no human in the loop.
> L95: - An **AI provider key** — OpenRouter recommended; Groq, Cerebras, OpenAI, Anthropic, and others via the Vercel AI 

## 星数曲线

```mermaid
xychart-beta
    title "testomatio/explorbot 星数(近 13 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27", "2027-01-01", "2027-01-02"]
    y-axis "stars" 111 --> 128
    line [112, 113, 115, 116, 117, 119, 121, 122, 123, 125, 126, 127, 127]
```

2026-12-04 112 → 2027-01-02 127（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `48ca82cac4b9` · [字段定义](../../DATASET.md)*
