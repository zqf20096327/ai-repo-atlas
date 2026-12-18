# testdriverai/testdriverai

⭐ 339 · JavaScript · 推送 2026-12-15 · [GitHub](https://github.com/testdriverai/testdriverai) · [官网](https://testdriver.ai) · 组织维护

**给开发团队的 AI 视觉 E2E 测试 SDK：测 Agent 与插件**

TestDriver SDK 是一个面向 E2E QA 测试的 JS 插件，基于 Vitest 运行：在云端沙箱中生成临时设备，用视觉 LLM 在真实 AI 应用（聊天机器人、VS Code 扩展、Chrome 扩展、桌面应用等）中构建确定性测试，运行后返回带视频回放的结果。使用前需注册 TestDriver 账号并配置 API key，init 命令会创建项目、安装 Vitest 依赖并为 AI 助手配置 MCP。覆盖第三方网页、桌面应用、OAuth 流程、iframe/canvas 等常规工具难以测试的场景。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Vitest JS 插件形式，npx testdriverai init 一键初始化项目
- 生成云端沙箱设备并用 AI 视觉执行测试
- 测试结果附带视频回放
- init 时为 VS Code/Cursor/Claude Desktop 等配置 MCP

## 适用场景

- 测试自家 Agent、MCP 服务器与插件在真实 AI 应用中的表现
- 覆盖第三方 Web/桌面应用等难做 E2E 自动化的流程
- 在仓库 CI 中运行 acceptance 测试任务

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7:  TestDriver tests your agents, MCP servers, and plugins inside the real AI applications your customers use. The SDK 
> L15: Don't ship bugs because flows are too hard to test. TestDriver helps engineering teams easily test, debug, and moni

## 星数曲线

```mermaid
xychart-beta
    title "testdriverai/testdriverai 星数(近 8 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-12-03", "2026-12-17", "2026-12-18"]
    y-axis "stars" 338 --> 358
    line [357, 346, 344, 343, 342, 341, 340, 339]
```

2026-11-19 357 → 2026-12-18 339（-18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `966b8d0c350c` · [字段定义](../../DATASET.md)*
