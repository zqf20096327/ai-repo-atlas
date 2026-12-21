# A16Nights/antigravity-azure-orbit

⭐ 3 · JavaScript · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/A16Nights/antigravity-azure-orbit) · [官网](https://github.com/A16Nights/antigravity-azure-orbit) · 个人维护 · 中文 README

**把外部模型挂载进 Antigravity 原生菜单的插件**

面向 Google Antigravity 的插件，通过底层补丁引擎向 `dist/languageServer.js` 注入启动参数，将 DeepSeek、OpenAI、Anthropic、Kimi、OpenRouter、Ollama 等外部渠道模型挂载到客户端左下角原生模型下拉菜单。Sidecar + MCP Server 架构，热读取 `custom_models.json` 实现增删模型零重启；提供 7 类渠道预设、`/v1/models` 拉取、密钥本机脱敏存储，并与同作者的「苍蓝协奏台」一键同步配置。需 Node.js >= 22，首次激活需运行生成的补丁脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 直挂 Antigravity 原生模型下拉菜单，支持别名与排序
- 热读取 custom_models.json，增删模型无需重启（Ctrl+R 刷新）
- 7 类渠道预设 + 一键拉取 /v1/models + 多关键词过滤
- 与苍蓝协奏台一键双向同步渠道、密钥与模型列表

## 适用场景

- 在 Antigravity 中直接选用 DeepSeek/Ollama 等外部模型作为主模型
- 统一管理多个 LLM 渠道并批量挂载模型
- 多插件主题与配置在同一客户端中跨插件同步

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L16: 面向 **Google Antigravity** 的原生主模型接入与侧栏可视化管理插件，与 **苍蓝协奏台（External Orchestrator）** 组成「苍蓝双子」：星轨让外部模型直接驶入左下角原生下拉菜单担任主脑，协
> L55: ### 4. Antigravity 2.32+ ~ 2.35+ 底层补丁引擎（`runtime/`）
> L80: > **前置要求**：**Node.js >= 22.0.0**（零第三方 npm 运行时依赖，纯 Node.js 原生 ESM 实现）。

## 星数曲线

```mermaid
xychart-beta
    title "A16Nights/antigravity-azure-orbit 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-21"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-21 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `7e7e7741e835` · [字段定义](../../DATASET.md)*
