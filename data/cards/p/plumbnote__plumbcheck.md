# plumbnote/plumbcheck

⭐ 3 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/plumbnote/plumbcheck) · [官网](https://plumbnote.github.io/plumbcheck/) · 个人维护

**AI agent 工具调用行为的单元测试库与 CLI**

将 agent 的工具调用转为可提交、可在 CI 运行的测试：以 JSON contract 描述允许/禁止的调用，从 fixture 重放工具响应，拦截禁用或未批准的调用并检测 prompt injection；提供 record（录制真实运行）、attack（注入变体）、eval（多模型对比通过率）三种流程。支持 JS 函数、LangChain/CrewAI/AutoGen 等框架适配器与任意 MCP client，附 GitHub Action、CLI、Studio 界面与 Windows 安装包。MIT，本地运行，无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 contract 的工具调用重放与拦截，含 prompt injection 攻击变体
- eval 模式对真实模型多次运行并对比通过率
- GitHub Action 输出 PR 评论、JUnit XML 与 HTML 报告
- 提供 MCP server，可由 Claude Desktop/Cursor 等 AI 助手驱动编写与运行测试

## 适用场景

- 在 CI 中对 agent 工具调用行为做回归门禁
- 测试 agent 是否抵抗隐藏在工具输出中的注入指令
- 录制真实运行生成可重放的 contract，替代手写 mock
- 对比不同模型在工具安全测试集上的表现

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: ### Unit tests for what your AI agent *does*.
> L26: |🔌 **Your stack**|A JavaScript function, LangChain, CrewAI, AutoGen, OpenAI Agents, Pydantic AI, Mastra, LlamaIndex
> L28: |✅ **CI in one step**|A GitHub Action with a pull request comment, JUnit XML, HTML/JSON/Markdown reports and a pass

## 星数曲线

```mermaid
xychart-beta
    title "plumbnote/plumbcheck 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-29"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2026-12-29 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `561a721bc092` · [字段定义](../../DATASET.md)*
