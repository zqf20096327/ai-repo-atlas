# WordPress/ai

⭐ 414 · PHP · GPL-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/WordPress/ai) · [官网](https://wordpress.org/plugins/ai/) · 组织维护

**给 WordPress 站点提供可选 AI 功能的模块化插件框架**

WordPress 官方 AI 插件，为作者、编辑、管理员提供一组默认关闭、逐项开启的 AI 功能（当前稳定功能为图像生成与编辑），以及 20 余项实验性能力，涵盖替代文本/摘要/翻译/标题等生成类任务、评论毒性审核、AI 请求日志与站点级 token 限额、MCP 与 WebMCP 智能体接入等。底层由 PHP AI Client SDK 与 Abilities API 等构建模块组合而成；本身不含供应商凭证与实现，需安装至少一个 AI Connector 插件并配置凭证。仅支持块编辑器（Gutenberg），不支持经典编辑器。供开发者、机构与主机商作为参考实现来构建或扩展 AI 工作流。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 20+ 实验性 AI 功能（摘要/翻译/alt 文本/TTS/评论审核等）与稳定的图像生成编辑功能
- 多供应商支持：通过 AI Connector 插件接入 OpenAI、Google、Anthropic 等
- AI 请求日志、月度 token 限额与连接器审批等治理机制
- MCP Access 与 WebMCP 实验支持 AI agent 操作站点能力

## 适用场景

- 在 WordPress 后台为文章生成摘要、标题、替代文本与翻译
- 站点管理员集中管理 AI 供应商凭证与月度用量限额
- 插件开发者基于 Abilities API 注册自定义 AI 能力

## 场景标签

`图像生成` `语音合成` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L24: * **Purpose:** Demonstrate and deliver AI features by combining the AI Building Blocks (PHP AI Client SDK, Abilitie
> L93: * **Experiment Framework** - Opt-in system that lets you enable only the AI features you want to use.
> L99: The AI plugin does not include provider credentials or provider implementations by itself. To use AI-powered featur

## 星数曲线

```mermaid
xychart-beta
    title "WordPress/ai 星数(近 15 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-23"]
    y-axis "stars" 399 --> 415
    line [400, 401, 403, 404, 406, 408, 405, 406, 410, 411, 412, 413, 412, 414, 414]
```

2026-11-24 400 → 2026-12-23 414（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `30b00cb7e927` · [字段定义](../../DATASET.md)*
