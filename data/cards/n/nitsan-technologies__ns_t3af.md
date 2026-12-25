# nitsan-technologies/ns_t3af

⭐ 24 · PHP · GPL-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/nitsan-technologies/ns_t3af) · [官网](https://t3planet.de/ai-foundation-fur-typo3) · 组织维护

**为 TYPO3 CMS 提供 MCP 服务器与多 LLM 管理的扩展**

一个 TYPO3 CMS 扩展，为站点内置 MCP 服务器、AI 工具目录与多 LLM 管理，可连接 Claude、Cursor、n8n 等 AI agent 读写 TYPO3 内容。后端模块统一配置提供商、提示词、权限与预算；支持 7 种 MCP 传输方式、OAuth 2.1、按扩展的月度预算上限，内容默认经自托管服务器直达所配置的 AI 提供商，也可完全本地运行。以 Composer 包形式分发于 TER 与 GitHub，许可 GPL-2.0-or-later，要求 TYPO3 12.4-14.x 与 PHP 8.2-8.5。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 MCP 服务器，支持 7 种传输方法与 OAuth 2.1/PKCE
- 多 LLM 管理：OpenAI、Anthropic、Gemini、Ollama 及 OpenAI 兼容提供商，含故障转移与预算上限
- 63 个可编辑提示词模板与 AI 用量日志（token、成本、导出）
- 基于 TYPO3 用户组的 AI 角色权限与批量内容操作

## 适用场景

- 让 Claude Desktop 或 Cursor 直接读写 TYPO3 站点内容
- 为多站点机构统一管理各扩展的 AI 提供商与预算
- 批量生成页面 meta 标签、翻译或替代文本并控制成本
- 为客户与外包人员按角色限制 AI 功能与额度

## 场景标签

`提示工程` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: AI Foundation gives TYPO3 CMS a built-in MCP server, AI tools and multi-LLM management to connect Claude, Cursor, n
> L41: * **Multi-LLM Management:** Configure OpenAI, Anthropic, Gemini, Ollama and any OpenAI-compatible provider. Set pri

## 星数曲线

```mermaid
xychart-beta
    title "nitsan-technologies/ns_t3af 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-02", "2026-12-25"]
    y-axis "stars" 23 --> 26
    line [25, 24, 24]
```

2026-11-26 25 → 2026-12-25 24（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `a959bc1c43eb` · [字段定义](../../DATASET.md)*
