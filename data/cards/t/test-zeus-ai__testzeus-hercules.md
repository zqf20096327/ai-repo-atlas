# test-zeus-ai/testzeus-hercules

⭐ 1,291 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/test-zeus-ai/testzeus-hercules) · [官网](https://testzeus.com/hercules) · 组织维护

**开源 QA 测试 agent：用自然语言步骤在真实浏览器跑端到端测试**

TestZeus 出品的开源 QA 引擎：用户用自然语言或 Gherkin 写测试用例，Hercules 在本机 Chromium 中执行每一步，由语言模型读取步骤并决定点击什么，代码执行动作并给出带截图的证据与通过/失败结果。支持 CLI（junit.xml、退出码）、本地 Web 测试 UI（实时观察、暂停接管浏览器）与通过 MCP 接入编码 agent 三种使用方式。可测 Web UI、API、数据库、移动端、可访问性与视觉布局，并带探索性测试模式。需要 Python 3.13+ 与一个模型端点，macOS/Linux。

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

- 自然语言/Gherkin 用例在真实 Chromium 中执行，逐步留截图与证据
- 三种使用方式：CLI、本地 Tester UI、经 MCP 供编码 agent 调用
- 覆盖 Web UI、API（OpenAPI/JSONPath）、数据库 SELECT、移动端与 axe-core 可访问性检查
- 支持本地模型（Ollama/llama.cpp/vLLM）或任意 OpenAI 兼容端点，hercules doctor 探测端点能力

## 适用场景

- 为 Web 应用写无需选择器的端到端回归测试并接入 CI
- 让 Claude Code/Cursor 等编码 agent 写用例、跑测试、读失败截图后自动修复
- 对 API 与数据库做结构化校验
- 用探索性测试模式自动找未写用例覆盖的 bug

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: Hercules is an open-source QA engine by TestZeus. You write test steps in plain
> L12: whether each step passed, with screenshots and evidence for every step. Language models
> L62: - **Coding agents**: Claude Code, Codex, Cursor, GitHub Copilot and Gemini CLI call Hercules over MCP. The agent

## 星数曲线

```mermaid
xychart-beta
    title "test-zeus-ai/testzeus-hercules 星数(近 22 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 1218 --> 1294
    line [1224, 1225, 1228, 1229, 1231, 1254, 1257, 1260, 1261, 1264, 1265, 1268, 1270, 1271, 1272, 1276, 1281, 1282, 1284, 1283, 1286, 1288]
```

2026-11-19 1,224 → 2026-12-18 1,288（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `03fd6e961be6` · [字段定义](../../DATASET.md)*
