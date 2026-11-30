# QAInsights/jmeter-ai

⭐ 67 · Java · MIT · 推送 2026-11-29 · [GitHub](https://github.com/QAInsights/jmeter-ai) · [官网](https://jmeter.ai) · 个人维护

**Apache JMeter 的 AI 插件：用自然语言构建和编辑测试计划**

以 JMeter 插件形式提供（JAR 或 Plugins Manager 安装），为性能测试工作流加入 AI 助手：多模型聊天、Agent Mode 通过 22 个工具自主编辑测试计划、右键生成 JSON/CSS/正则/边界提取器（无需 API key）、JSR223 脚本 AI 重构、上下文感知命令、Workload Designer（无需 AI 调用）、Make it pass 自动修复失败运行等。支持 Claude Code/Codex/OpenCode 等 CLI 后端及内置 MCP server。要求 JMeter 5.6.3+ 与 Java 17+；内置 Free 通道有消息配额且不支持 Agent Mode。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent Mode 通过 22 个工具自主编辑测试计划，需连接支持的服务
- Extract this 无需 API key 即可生成并验证多种提取器
- 支持 API 与 CLI 两类提供方（Claude Code、Codex、OpenCode）及 AI CLI 终端
- 聊天会话持久化到 ~/.jmeter-ai/sessions/，可导出 Markdown/HTML

## 适用场景

- 用一句提示生成含断言与汇总报告的负载测试
- 在 JMeter 内通过对话优化、审查和修复测试计划
- JSR223 脚本右键重构与格式化
- 无 AI key 时使用 Workload Designer 规划压测负载

## 场景标签

 · 领域:软件测试/性能测试工具

## 证据(README 行号)

> L5: **AI-powered assistant for Apache JMeter**
> L43: |🤖 **Agent Mode**|AI autonomously edits your test plan through 22 tools with API-backed Claude, OpenAI, Gemini, Dee
> L55: **Requirements:** Apache JMeter 5.6.3+ running on Java 17 or newer. Feather Wand is compiled for Java 17 (class ver

## 星数曲线

```mermaid
xychart-beta
    title "QAInsights/jmeter-ai 星数(近 6 点)"
    x-axis ["2026-10-28", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-20", "2026-11-30"]
    y-axis "stars" 64 --> 68
    line [65, 66, 65, 66, 67, 67]
```

2026-10-28 65 → 2026-11-30 67（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `d74455056a56` · [字段定义](../../DATASET.md)*
