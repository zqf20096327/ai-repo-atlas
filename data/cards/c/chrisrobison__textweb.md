# chrisrobison/textweb

⭐ 104 · JavaScript · MIT · 推送 2026-11-18 · [GitHub](https://github.com/chrisrobison/textweb) · [官网](https://textweb.net) · 个人维护

**为 AI agent 渲染网页文本网格的工具，无需截图与视觉模型**

TextWeb 将网页渲染为保留空间布局的结构化文本网格，交互元素带 [ref] 编号供 agent 点击/输入，替代截图+视觉模型路径。基于真实 Chromium 渲染（Playwright），支持完整 JS 执行；提供 MCP Server、OpenAI/Anthropic function calling 工具定义、LangChain/CrewAI 集成、HTTP API 与 Node.js 库五种接入方式；支持增量 diff 快照、模态隔离、会话状态持久化与稳定 CSS 选择器生成。MIT 许可，npm 全局安装。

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

- 将网页渲染为 2-5KB 文本网格，保留空间布局并标注可交互 [ref] 元素
- 真实 Chromium 渲染，完整 JS/CSS/动态内容支持，无需视觉模型
- MCP Server、function calling、LangChain/CrewAI、HTTP API、Node.js 库五种接入方式
- diff 快照下 ref 编号跨快照稳定，模态隔离阻止无效点击

## 适用场景

- 让 LLM agent 直接读取网页并按 ref 编号执行点击/输入操作
- 替代截图+视觉模型方案，降低 token 与成本开销
- 为 Claude Desktop/Cursor 等客户端添加网页浏览能力
- 多步表单/ATS 申请流程等需要会话保持与异步等待的 agent 工作流

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **A text-grid web renderer for AI agents — see the web without screenshots.**
> L45: TextWeb works with any AI agent framework. Pick your integration:

## 星数曲线

```mermaid
xychart-beta
    title "chrisrobison/textweb 星数(近 3 点)"
    x-axis ["2026-10-29", "2026-11-15", "2026-12-01"]
    y-axis "stars" 102 --> 105
    line [103, 104, 104]
```

2026-10-29 103 → 2026-12-01 104（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `ecd0ab2be40c` · [字段定义](../../DATASET.md)*
