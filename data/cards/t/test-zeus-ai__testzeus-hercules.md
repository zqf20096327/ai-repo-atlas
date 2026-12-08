# test-zeus-ai/testzeus-hercules

⭐ 1,276 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/test-zeus-ai/testzeus-hercules) · [官网](https://testzeus.com/hercules) · 组织维护

**开源测试 agent：自然语言写用例，真实浏览器出结果**

TestZeus 出品的开源 QA 测试引擎：用户以纯语言编写测试步骤，模型读取步骤并决定点击目标，代码在本地真实 Chromium 浏览器中执行操作并校验结果，每步保留截图与证据。提供命令行、本地 Web Tester UI 与 MCP 接入编码代理三种使用方式；覆盖 Web UI、API、数据库、移动端、无障碍与视觉检查及探索性测试。需 macOS/Linux、Python 3.13+ 与一个模型端点。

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

- 纯语言用例在真实 Chromium 中执行，每步产出截图与证据
- 通过 OpenAI chat-completions API 对接任意兼容端点（本地 Ollama/llama.cpp/vLLM 或托管 API）
- MCP 方式接入 Claude Code、Codex、Cursor、GitHub Copilot、Gemini CLI
- 支持 axe-core 无障碍检查、视觉基线、探索性测试与 BrowserStack/Sauce Labs 云测试

## 适用场景

- 不用写选择器就能给 Web 应用做端到端回归测试
- 让编码代理写用例、跑测试、读失败截图并修复代码
- 从 OpenAPI 文档批量生成 API 测试用例
- 长时间自动探索寻找没被测试覆盖的 bug

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: Hercules is an open-source QA engine by TestZeus. You write test steps in plain
> L16: It is for developers and testers who want end-to-end tests without writing selectors,

## 星数曲线

```mermaid
xychart-beta
    title "test-zeus-ai/testzeus-hercules 星数(近 22 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1211 --> 1277
    line [1216, 1218, 1220, 1221, 1222, 1223, 1224, 1225, 1228, 1229, 1231, 1254, 1257, 1260, 1261, 1264, 1265, 1268, 1270, 1271, 1272, 1272]
```

2026-11-08 1,216 → 2026-12-08 1,272（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `40eda913b088` · [字段定义](../../DATASET.md)*
