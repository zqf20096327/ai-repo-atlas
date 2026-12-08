# khzg/ChatGPT

⭐ 32 · JavaScript · NOASSERTION · 推送 2026-11-18 · [GitHub](https://github.com/khzg/ChatGPT) · [官网](https://addons.mozilla.org/en-US/firefox/addon/chatgpt-everywhere/) · 个人维护

**Firefox 浏览器的 AI 工具目录与会话管理扩展**

面向 Firefox 用户的 AI 工作区扩展：内置 41 个 AI 网站的可搜索目录（支持侧边栏打开）、本地会话管理器（保存/搜索/导出对话）、112 个内置提示词模板库、页面摘要与右键选中动作，以及 YouTube-to-Gemini 提示词工作流。本扩展自身不调用 AI API、不生成 AI 输出，只准备提示词并交由用户粘贴到所选服务商网站。本地优先存储，无需服务商 API key；部分功能（Multi-Chat、研究项目、全部提示词）属付费 Complete Pro（$4/3 个月）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 41 个 AI 网站的分类可搜索目录，支持新标签页或侧边栏打开
- 本地会话管理器：保存、文件夹/标签组织、搜索与 JSON 导出
- 112 个内置提示词模板（41 免费/71 Pro）与自定义提示词库
- 右键选中文字准备摘要/翻译/改写等提示词，结果在侧边栏显示

## 适用场景

- 在浏览器侧边栏快速打开常用的 AI 聊天网站
- 把 ChatGPT/Claude/Gemini 等网站的对话保存到本地分类管理
- 选中网页文字一键准备摘要或翻译提示词
- 把 YouTube 视频链接组织成 Gemini 提示词工作流

## 场景标签

`提示工程` `聊天机器人` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L48: The extension does **not** generate an AI summary on its own. It prepares the prompt for the AI provider you choose
> L16:  No API keys required
> L25: **No OpenAI, Anthropic, Google, or other provider API key or separate AI Chat Everywhere account is required.** The

## 星数曲线

```mermaid
xychart-beta
    title "khzg/ChatGPT 星数(近 2 点)"
    x-axis ["2026-11-08", "2026-12-08"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-11-08 32 → 2026-12-08 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `e92d1fd977ca` · [字段定义](../../DATASET.md)*
