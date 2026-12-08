# chrisrobison/textweb

⭐ 104 · JavaScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/chrisrobison/textweb) · [官网](https://textweb.net) · 个人维护

**给 AI agent 用的网页文本网格渲染器，无需截图**

基于 Playwright 的 Node 库/CLI/服务：用真实浏览器执行 JavaScript 后，将网页映射为保留空间布局的文本网格，交互元素以 [ref] 编号标注，供 LLM 直接读取并发出 click/type 等指令。提供 CLI、HTTP API、Node 库、MCP 服务器及 14 个 textweb_* 工具，另有 OpenAI/Anthropic function calling、LangChain、CrewAI 集成。README 中标注了未验证部分（live 测试、速度与体积数字），并声明仅文本输出丢失图像与颜色信息。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将网页渲染为保留空间布局的文本网格，交互元素带 [ref] 编号
- 提供 CLI、HTTP API、Node 库与 MCP 服务器（14 个 textweb_* 工具）多种集成方式
- 支持弹性列压缩、模态隔离、快照 diff 与 ref 稳定编号
- 完整 JavaScript 执行，无需视觉模型

## 适用场景

- 让 agent 以文本方式浏览和操作网页，替代截图+视觉模型流程
- 通过 MCP 给 Claude Desktop/Cursor 等客户端添加网页浏览工具
- 多步表单填写等需要稳定 ref 编号与 diff 的 agent 流程

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **A text-grid web renderer for AI agents — see the web without screenshots.**
> L28: `AgentBrowser` (`src/browser.js`) wraps Playwright. The CLI, HTTP server and MCP server are thin front-ends over th
> L109: TextWeb works with any AI agent framework. Pick your integration:

## 星数曲线

```mermaid
xychart-beta
    title "chrisrobison/textweb 星数(近 3 点)"
    x-axis ["2026-11-08", "2026-11-15", "2026-12-08"]
    y-axis "stars" 102 --> 105
    line [103, 104, 104]
```

2026-11-08 103 → 2026-12-08 104（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `c2e494c4774e` · [字段定义](../../DATASET.md)*
