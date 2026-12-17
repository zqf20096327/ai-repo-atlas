# WordPress/ai

⭐ 412 · PHP · GPL-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/WordPress/ai) · [官网](https://wordpress.org/plugins/ai/) · 组织维护

**为 WordPress 提供可选启用的 AI 功能与实验框架**

WordPress 官方 AI 插件，为作者、编辑和管理员在站点内提供一组默认关闭、需手动启用的 AI 功能：稳定 Feature 目前为图像生成与编辑，另有 20 余项 Experiments 覆盖替代文本、摘要、翻译、标题/摘要/Slug 生成、文本转语音、评论审核、AI Workspace 站点对话等。底层通过 PHP AI Client SDK 与 Abilities API 组合实现，AI 能力依赖另行安装的 AI Connector 插件接入 provider，API key 可选 libsodium 加密存储。仅支持区块编辑器（Gutenberg），不支持经典编辑器。面向 WordPress 用户、内容创作者、站点管理员及学习 AI API 的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 默认关闭的 opt-in Feature/Experiment 生命周期体系
- 多 Provider 支持：通过 AI Connector 插件接入 OpenAI、Google、Anthropic 等
- MCP Access 与 WebMCP 让 AI agent 通过 MCP 使用站点能力
- API key 的 libsodium 静态加密（需 WP_SECRETS_KEY）

## 适用场景

- 在区块编辑器内从文章内容生成和编辑图片
- 批量生成图片替代文本、摘要、标题与 SEO 元描述
- 让管理员通过 AI Workspace 对话查询并修改站点内容
- 为 agent 开放站点 abilities 的 MCP 访问控制

## 场景标签

`图像生成` `AI 写作` `语音合成` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L15: The AI plugin provides a set of opt-in AI features for authors, editors, and admins directly within WordPress. It s
> L24: * **Purpose:** Demonstrate and deliver AI features by combining the AI Building Blocks (PHP AI Client SDK, Abilitie
> L95: * **Multi-Provider Support** - Works with AI Connector plugins for providers such as OpenAI, Google, and Anthropic.

## 星数曲线

```mermaid
xychart-beta
    title "WordPress/ai 星数(近 17 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 394 --> 414
    line [395, 396, 397, 398, 400, 401, 403, 404, 406, 408, 405, 406, 410, 411, 412, 413, 413]
```

2026-11-18 395 → 2026-12-17 413（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `2480154a45d5` · [字段定义](../../DATASET.md)*
