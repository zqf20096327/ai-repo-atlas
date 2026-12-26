# AL-MARID/Lorph

⭐ 34 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/AL-MARID/Lorph) · [官网](https://lorph-576d0.web.app) · 个人维护

**本地优先的多提供商 AI 聊天、深度研究与自治代理平台**

React 19 + Node.js/Express 全栈应用，将三种会话模式整合于单一工作区：流式标准聊天（支持本地文档 OCR/PDF/DOCX/XLSX 解析）、多迭代深度研究引擎（查询分解、多源检索、带引用的综合回答），以及带审批门与回滚的自治编码与浏览器代理（32 个注册工具、TaskGraph 任务规划、AST 代码图）。安全机制包括 AES 加密密钥库、SSRF 防护、低权限命令执行。提供完整阿拉伯语 RTL/英语双语界面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 46 个预编目免费/社区提供商（488 模型）+ 6 个官方内置提供商 + 自定义 OpenAI/Anthropic/Ollama/Gemini 兼容端点
- 自治代理含 32 个注册工具、审批分级（6 个 ToolRiskTier）、工作区 diff 与回滚
- 深度研究引擎：查询分解、Wikipedia/YouTube/HTML 多路检索、Cheerio 抓取、引用合成
- MCP 服务器接入与懒加载 SKILL.md 技能包，Playwright 实时浏览器验证

## 适用场景

- 在单一本地界面中使用多个云端与本地 LLM 提供商聊天
- 让代理在受控审批下执行本地编码任务并回滚变更
- 运行多迭代网络深度研究并生成带引用的综合报告
- 接入 MCP 服务器扩展代理工具集

## 场景标签

`模型网关` `浏览器自动化` `聊天机器人` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L7: Lorph is a full-stack, local-first AI platform combining **high-speed multi-provider chat**, **iterative Deep Web Re
> L23: |**Autonomous Agent**|Agent Mode|Full local-first engineering runtime with task planning (`TaskGraph`), **32 regist

## 星数曲线

```mermaid
xychart-beta
    title "AL-MARID/Lorph 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-12-25 34 → 2026-12-26 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `02b1518eecd0` · [字段定义](../../DATASET.md)*
