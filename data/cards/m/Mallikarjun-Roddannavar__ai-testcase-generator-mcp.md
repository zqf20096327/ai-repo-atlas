# Mallikarjun-Roddannavar/ai-testcase-generator-mcp

⭐ 16 · TypeScript · MIT · 推送 2026-11-24 · [GitHub](https://github.com/Mallikarjun-Roddannavar/ai-testcase-generator-mcp) · 个人维护

**面向 QA 工程师的 MCP 服务器：从 API 元数据生成测试用例 Excel**

基于 TypeScript 的 MCP（stdio）服务器，提供 generate_tests_excel 工具：输入端点、HTTP 方法、payload 及附加说明，经 prompt 驱动调用可配置的 LLM 生成正向、负向与边界用例，导出为含序号、用例名、前置条件、步骤、预期结果列的 Excel 测试计划，日志写入工作目录。可在 Claude Desktop、Cline、Hermes Agent 等 MCP 客户端中配置运行，需自备 Groq API key；提供 MCP Inspector 调试脚本与 MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- generate_tests_excel 工具从端点元数据生成 Excel 测试计划
- prompt 模板驱动，LLM 可配置（Groq、OpenAI、Anthropic）
- 支持 Claude Desktop、Cline（VS Code）、Hermes Agent 等 MCP 客户端接入
- 内置 Winston 日志与 npm run inspector 调试脚本

## 适用场景

- 根据 API 端点和 payload 自动生成测试计划文档
- 在 Claude Desktop / Cline 中以对话方式产出测试用例 Excel
- 为测试自动化流程补充边界与异常用例

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L6: An **Model Context Protocol(MCP) server** that generates comprehensive **API test plans** (positive, negative, and b
> L10: - AI-powered tool for generating exhaustive test case plans from API endpoints and payloads
> L23: - 🧠 **Prompt-driven test generation** with configurable LLM (Groq, OpenAI, Anthropic).

## 星数曲线

```mermaid
xychart-beta
    title "Mallikarjun-Roddannavar/ai-testcase-generator-mcp 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-01 16 → 2026-12-30 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `74d2845133ad` · [字段定义](../../DATASET.md)*
