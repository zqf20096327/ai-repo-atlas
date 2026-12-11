# WordPress/ai

⭐ 410 · PHP · GPL-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/WordPress/ai) · [官网](https://wordpress.org/plugins/ai/) · 组织维护

**给 WordPress 站点提供可选 AI 功能的模块化插件**

WordPress 官方 AI 插件，为作者、编辑和管理员提供一组默认关闭、逐项开启的 AI 功能与实验：图像生成与编辑（稳定 Feature）及摘要、翻译、替代文本生成、标题/摘录/Slug 生成、评论审核、Text to Speech、MCP 接入等 20 余个 Experiments。自身不含模型接入，需安装 AI Connector 插件并配置凭据方可使用；仅支持 Block Editor（Gutenberg），不支持 Classic Editor。同时作为 AI Building Blocks（PHP AI Client SDK、Abilities API）的参考实现，供开发者、代理商与主机商扩展。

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

- 默认全部关闭，Feature 与 Experiment 两级生命周期管理
- 通过 AI Connector 插件接入 OpenAI、Google、Anthropic 等提供商
- 提供 MCP Access 与 WebMCP 等 agent 接入实验
- API 密钥可用 libsodium 静态加密（Key Encryption 实验）

## 适用场景

- 在 Gutenberg 编辑器里生成或编辑文章配图
- 为上传图片批量生成替代文本与文章摘录
- 让 AI 助手读取站点内容并起草修改方案供管理员批准
- 作为参考实现开发自己的 WordPress AI 实验与连接器插件

## 场景标签

`AI 助手` `图像生成` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L15: The AI plugin provides a set of opt-in AI features for authors, editors, and admins directly within WordPress. It s
> L54: * **Image Generation and Editing** - Create and edit images from post content in the editor, also via the Media Lib
> L98: The AI plugin does not include provider credentials or provider implementations by itself. To use AI-powered featur

## 星数曲线

```mermaid
xychart-beta
    title "WordPress/ai 星数(近 18 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-11"]
    y-axis "stars" 386 --> 412
    line [388, 389, 390, 392, 395, 396, 397, 398, 400, 401, 403, 404, 406, 408, 405, 406, 410, 410]
```

2026-11-12 388 → 2026-12-11 410（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `e64eb98c744d` · [字段定义](../../DATASET.md)*
