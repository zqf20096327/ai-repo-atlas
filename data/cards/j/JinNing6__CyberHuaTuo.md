# JinNing6/CyberHuaTuo

⭐ 11 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/JinNing6/CyberHuaTuo) · [官网](https://jinning6.github.io/CyberHuaTuo/?from=github) · 个人维护 · 中文 README

**给 AI agent 开发者的报错诊断与修复工具**

面向 AI agent 开发者的诊断工具：粘贴报错后按「望闻问切」流程定位根因并给出修复步骤，覆盖 LangChain、MCP、CrewAI 等框架的已知问题案例；另含六经脉安全体检（沙箱隔离、密钥管理、提示词安全等评分）、养生药方库与 GitHub Issue 自动推荐 Bot。提供 CLI、MCP server 与 Web UI 三种入口；向量检索无需 API Key，AI 诊断与安全体检需配置 LLM Key（经 LiteLLM 网关）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 望闻问切四步诊断流程，输出根因+可复制修复代码+版本锁定说明
- CLI 与 MCP 双入口，MCP 工具均有对应 CLI 命令
- 六经脉安全体检：沙箱隔离、密钥管理、提示词安全等维度评分
- 离线 CLI 示例不需模型 Key 即可运行

## 适用场景

- 调试 LangChain/CrewAI/MCP 报错并获取版本对应的修复步骤
- 对 agent 代码做安全审计与健康评分
- 在 Cursor/Claude 等 AI 编辑器中以 MCP 方式调用诊断能力
- 在仓库 Issue 中自动推荐修复药方

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L23: cyberhuatuo cure "ImportError: cannot import name ChatOpenAI from langchain" --framework langchain
> L342: |🔌 **MCP**|`cyberhuatuo-mcp`|AI editors (Cursor / Claude / VS Code)|
> L388: |**LLM Gateway**|LiteLLM (OpenAI / Anthropic / DeepSeek / Gemini / Ollama)|

## 星数曲线

```mermaid
xychart-beta
    title "JinNing6/CyberHuaTuo 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-24 11 → 2026-12-26 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `2b5e817b6f32` · [字段定义](../../DATASET.md)*
