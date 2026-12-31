# test-zeus-ai/testzeus-hercules

⭐ 1,301 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/test-zeus-ai/testzeus-hercules) · [官网](https://testzeus.com/hercules) · 组织维护

**面向开发者与测试者的开源 QA 测试 agent：自然语言跑端到端测试**

TestZeus 开发的开源 QA 引擎：用户以自然语言或 JSON/Gherkin 编写测试步骤，模型读取步骤并决定点击什么，代码在本地真实 Chromium 中执行动作并核对结果，每步附截图与证据。支持命令行、本地 Tester UI 两种运行方式，并可通过 MCP 接入 Claude Code、Codex、Cursor 等编码 agent。覆盖 Web UI、API、数据库只读查询、移动端（Appium/设备云）、无障碍与视觉检查及探索性测试。需 Python 3.13+ 与模型端点，本地模型路径要求 16GB 以上内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自然语言测试步骤在真实浏览器中执行，输出逐步截图与证据
- 三种使用方式：CLI（junit.xml/退出码进 CI）、Tester UI、经 MCP 由编码 agent 调用
- 通过 OpenAI chat-completions API 兼容任意端点：本地 Ollama/llama.cpp/vLLM、OpenRouter、LiteLLM 代理
- 覆盖 Web/API/数据库/移动端/无障碍/视觉/探索性测试，支持 BrowserStack 等测试云与自托管 Hearth 农场

## 适用场景

- 为 Web 应用编写无需选择器的端到端测试并在 CI 中运行
- 让编码 agent 在改完代码后自动跑一轮真实浏览器测试
- 用 OpenAPI 导入生成 API 测试用例并校验状态码与 JSON Schema
- 在模拟手机或 Appium 上测移动端 Web 与原生应用

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: Hercules is an open-source QA engine by TestZeus. You write test steps in plain
> L16: It is for developers and testers who want end-to-end tests without writing selectors,
> L212: - **Web UIs**: clicks, typing, selects, checkboxes, hover, keys, waits, navigation;

## 星数曲线

```mermaid
xychart-beta
    title "test-zeus-ai/testzeus-hercules 星数(近 21 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 1261 --> 1304
    line [1264, 1265, 1268, 1270, 1271, 1272, 1276, 1281, 1282, 1284, 1283, 1286, 1288, 1291, 1292, 1293, 1294, 1295, 1297, 1301, 1301]
```

2026-12-02 1,264 → 2026-12-31 1,301（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `d00062512796` · [字段定义](../../DATASET.md)*
