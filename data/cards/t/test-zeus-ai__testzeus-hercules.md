# test-zeus-ai/testzeus-hercules

⭐ 1,294 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/test-zeus-ai/testzeus-hercules) · [官网](https://testzeus.com/hercules) · 组织维护

**开源 QA 测试 agent：自然语言步骤驱动真实浏览器完成端到端验证**

TestZeus 出品的开源 QA 引擎：用户以纯语言或 JSON/Gherkin 编写测试步骤，Hercules 在本机真实 Chromium 浏览器中逐步执行，语言模型读取步骤决定点击与操作，代码执行动作并校验结果，每步输出截图与证据。支持 UI、API、数据库只读查询、移动端（Appium/BrowserStack 等）、无障碍与视觉检查及探索性测试。提供命令行、本地 Tester UI 与 MCP 接入编码 agent 三种使用方式，输出 junit.xml/run.json 供 CI 使用。需 Python 3.13+ 与模型端点。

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

- 自然语言测试步骤在真实浏览器中执行，每步留存截图证据
- 通过 OpenAI 兼容 API 接入任意端点（本地 Ollama/llama.cpp/vLLM 或托管服务）
- 支持 CLI、Tester UI 与 MCP 三种使用方式，可被 Claude Code/Codex/Cursor 等调用
- 覆盖 UI、API、数据库、移动端、无障碍与视觉验证

## 适用场景

- 不写选择器就能给 Web 应用做端到端测试
- 让编码 agent 在改完代码后自动跑真实浏览器验证
- 把测试结果以 junit.xml/exit code 集成进 CI 流水线
- 对 API 和数据库做结构化断言检查

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: Hercules is an open-source QA engine by TestZeus. You write test steps in plain
> L13: read the steps and decide what to click; code carries out the actions and checks the
> L62: - **Coding agents**: Claude Code, Codex, Cursor, GitHub Copilot and Gemini CLI call Hercules over MCP. The agent

## 星数曲线

```mermaid
xychart-beta
    title "test-zeus-ai/testzeus-hercules 星数(近 24 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1223 --> 1300
    line [1229, 1231, 1254, 1257, 1260, 1261, 1264, 1265, 1268, 1270, 1271, 1272, 1276, 1281, 1282, 1284, 1283, 1286, 1288, 1291, 1292, 1293, 1294, 1294]
```

2026-11-24 1,229 → 2026-12-23 1,294（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `e40e35ed594e` · [字段定义](../../DATASET.md)*
