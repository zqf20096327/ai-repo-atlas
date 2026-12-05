# WordPress/ai

⭐ 405 · PHP · GPL-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/WordPress/ai) · [官网](https://wordpress.org/plugins/ai/) · 组织维护

**WordPress 官方 AI 插件：为站点提供可选启用的 AI 功能与实验**

WordPress AI 团队维护的规范化插件，以 Features as Plugins 模式构建，整合 PHP AI Client SDK 与 Abilities API 等 AI Building Blocks。默认全部关闭，用户在 Settings → AI 中按需开启稳定 Feature（如图像生成与编辑）或 Experiment（如摘要、翻译、Alt 文本生成、AI Workspace 站点对话、MCP Access 等约 25 项实验）。插件本身不含任何 provider 凭据或实现，需另装 AI Connector 插件并配置 API key；API key 可经 libsodium 加密存储。仅支持 Block Editor，不支持 Classic Editor。定位为开发者、机构与主机的参考实现，可分叉扩展。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 约 25 项 opt-in 实验：标题/摘要/翻译/Alt 文本生成、AI Workspace 站点对话、Text to Speech 等
- 多 Provider 支持：通过 AI Connector 插件接入 Anthropic、Google、OpenAI 等
- MCP Access 与 WebMCP 实验控制 AI agent 可用的能力
- API key 使用 libsodium 静态加密，实验框架按需启用功能

## 适用场景

- 在 Gutenberg 编辑器中生成/编辑文章配图
- 为图片批量生成替代文本与 SEO 元描述
- 让 AI 助手读取站点内容并起草修改建议
- 将站点内容以 Markdown 形式提供给 AI agent

## 场景标签

`AI 助手` `图像生成` `语音合成` `AI 写作` · 领域:对话与助手

## 证据(README 行号)

> L15: The AI plugin provides a set of opt-in AI features for authors, editors, and admins directly within WordPress. It s
> L54: * **Image Generation and Editing** - Create and edit images from post content in the editor, also via the Media Lib
> L61: * **Alt Text Generation** - Generates descriptive alt text for images using AI vision models.

## 星数曲线

```mermaid
xychart-beta
    title "WordPress/ai 星数(近 20 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 362 --> 412
    line [380, 366, 385, 387, 388, 389, 390, 392, 395, 396, 397, 398, 400, 401, 403, 404, 406, 408, 405, 405]
```

2026-11-02 380 → 2026-12-05 405（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `557e15d6e13c` · [字段定义](../../DATASET.md)*
