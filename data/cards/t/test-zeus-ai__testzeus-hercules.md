# test-zeus-ai/testzeus-hercules

⭐ 1,268 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/test-zeus-ai/testzeus-hercules) · [官网](https://testzeus.com/hercules) · 组织维护

**开源 QA 测试 agent：用自然语言在真实浏览器跑端到端测试**

TestZeus 开发的开源 QA 引擎：用户以自然语言写测试步骤，模型读取步骤并决定点击操作，代码在真实 Chromium 浏览器执行动作并校验结果，每步保留截图与证据。支持命令行、本地 Tester UI 与通过 MCP 接入的编码 agent 三种用法；可测 Web UI、API、数据库、移动端，内置 axe-core 无障碍检查、视觉基线与探索性测试。提供 v1 用例迁移导入，导出为 Playwright/pytest 代码后运行无需模型。需 Python 3.13+ 与模型端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言测试步骤在真实 Chromium 浏览器执行，逐步留存截图与证据
- 三种运行方式：CLI（含 CI 退出码与 junit.xml）、本地 Tester UI、编码 agent 经 MCP 调用
- 覆盖 Web UI、API（OpenAPI 导入）、数据库 SELECT、移动端（Playwright 设备档案与 Appium）
- 通过 OpenAI chat-completions 兼容接口接入本地或托管模型端点

## 适用场景

- 不写选择器就能给 Web 应用做端到端回归测试
- 让编码 agent 在改完代码后自动编写并运行浏览器验证
- 对 API 和数据库做带断言的结构化校验
- 用探索模式挖掘未被测试覆盖的 bug

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: Hercules is an open-source QA engine by TestZeus. You write test steps in plain
> L58: - **Coding agents**: Claude Code, Codex, Cursor, GitHub Copilot and Gemini CLI call Hercules over MCP. The agent

## 星数曲线

```mermaid
xychart-beta
    title "test-zeus-ai/testzeus-hercules 星数(近 21 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04"]
    y-axis "stars" 1193 --> 1274
    line [1209, 1210, 1199, 1216, 1218, 1220, 1221, 1222, 1223, 1224, 1225, 1228, 1229, 1231, 1254, 1257, 1260, 1261, 1264, 1265, 1268]
```

2026-11-01 1,209 → 2026-12-04 1,268（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `b790d655d915` · [字段定义](../../DATASET.md)*
