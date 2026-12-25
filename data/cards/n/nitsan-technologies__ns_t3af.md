# nitsan-technologies/ns_t3af

⭐ 24 · PHP · GPL-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/nitsan-technologies/ns_t3af) · [官网](https://t3planet.de/ai-foundation-fur-typo3) · 组织维护

**为 TYPO3 CMS 提供 MCP 服务器与多 LLM 管理的扩展**

TYPO3 CMS 扩展，内置 MCP 服务器使 Claude Desktop、Cursor、n8n 等 agent 可直接读写 TYPO3 内容，无需自定义中间件；支持 7 种传输方式、OAuth 2.1+PKCE、IP 白名单与多站点代理模式。后端模块集中管理多个 LLM 提供商（含 Ollama 本地运行），按扩展设置预算上限与故障转移顺序，并提供基于角色的权限、请求级用量日志与 63 个可编辑提示模板。GPL-2.0-or-later 许可，经 Composer 安装，自托管于自有基础设施、使用自有密钥。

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

- 内置 MCP 服务器，支持 7 种传输方式与 OAuth 2.1/PKCE、IP 白名单
- 多 LLM 管理：OpenAI/Anthropic/Gemini/Ollama 及 OpenAI 兼容提供商，含预算上限与故障转移
- 63 个可编辑提示模板、角色权限向导与请求级用量日志（30 天汇总、CSV 导出）
- 批量 AI 操作与 Symfony Console 命令/Scheduler 任务自动化

## 适用场景

- 让 Claude Desktop 或 Cursor 直接读写 TYPO3 内容
- 多站点机构统一控制 AI 提供商、预算与权限
- 通过 Ollama 在本地基础设施上运行 AI 功能
- 批量生成页面元标签、翻译与图片替代文本

## 场景标签

`模型网关` · 领域:Agent 开发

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f5bd228d1f80` · [字段定义](../../DATASET.md)*
