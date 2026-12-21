# test-zeus-ai/testzeus-hercules

⭐ 1,293 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/test-zeus-ai/testzeus-hercules) · [官网](https://testzeus.com/hercules) · 组织维护

**开源 QA 测试 agent：自然语言驱动浏览器/API 测试**

TestZeus 开发的开源端到端测试引擎：用户用自然语言或 JSON/Gherkin 编写测试用例，Hercules 在本机真实 Chromium 浏览器中执行，逐步给出通过/失败结论并保存截图等证据；语言模型负责读取步骤并决定点击操作，代码执行动作与结果检查。提供 CLI（含 CI 退出码、JUnit 输出）、本地 Tester Web UI（可暂停/接管浏览器）以及经 MCP 供编码 agent 调用三种方式。需 Python 3.13+ 与模型端点，本地模型路径建议至少 16 GB 内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言/JSON/Gherkin 用例在真实浏览器执行，逐步截图留证
- 支持 Web UI、API（OpenAPI/JSON Schema）、数据库只读查询、移动端与探索性测试
- 可通过 MCP 被 Claude Code、Codex、Cursor、GitHub Copilot、Gemini CLI 调用
- 支持 Ollama 等本地模型及任意 OpenAI 兼容端点、LiteLLM 代理

## 适用场景

- 为 Web 应用编写无需选择器的端到端测试并在 CI 中运行
- 让编码 agent 对自己刚改的代码自动跑浏览器验证
- 对 API 和数据库做结构化断言测试
- 用探索模式自动找未被用例覆盖的 bug

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: Hercules is an open-source QA engine by TestZeus. You write test steps in plain
> L12: whether each step passed, with screenshots and evidence for every step. Language models
> L62: - **Coding agents**: Claude Code, Codex, Cursor, GitHub Copilot and Gemini CLI call Hercules over MCP. The agent

## 星数曲线

```mermaid
xychart-beta
    title "test-zeus-ai/testzeus-hercules 星数(近 23 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 1222 --> 1299
    line [1228, 1229, 1231, 1254, 1257, 1260, 1261, 1264, 1265, 1268, 1270, 1271, 1272, 1276, 1281, 1282, 1284, 1283, 1286, 1288, 1291, 1292, 1293]
```

2026-11-22 1,228 → 2026-12-21 1,293（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `5a37c2478d8b` · [字段定义](../../DATASET.md)*
