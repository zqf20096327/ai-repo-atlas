# Manho/Panelize

⭐ 103 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Manho/Panelize) · [官网](https://panelize.dev) · 个人维护 · 中文 README

**一次发送提示词到多家 AI 并排对比回答的浏览器扩展**

Chrome/Edge 开源扩展：在统一输入框发送一条提示词及附件（PDF、图片等）到最多 12 个面板，并排显示各家回答。内置 14 个提供方面板，直接加载其官网并复用用户已有登录，无需 API key；另可添加任意 AI 聊天网站和 OpenAI 兼容 API 端点。提供 22 种布局、逐面板投递校验与失败重试、对比结果导出图片、提示词库、临时聊天模式，API key 仅存本地 IndexedDB。通过 Chrome Web Store / Edge Add-ons 安装，Firefox 构建当前不维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一次发送到最多 12 个面板，逐面板投递校验与失败重试
- 内置 14 个提供方，复用官网登录、无需 API key
- 支持自定义 AI 网站与 OpenAI 兼容 API（含本地 Ollama 零 CORS 配置）
- 22 种布局、面板静音/最大化/拖拽排序、对比结果导出为图片

## 适用场景

- 同时向 ChatGPT、Claude、Gemini 等提问并对比回答
- 对比本地 Ollama 模型与云端 API 的输出
- 把多个模型的回答整理成图片分享
- 用提示词库管理可复用提示词并批量发送

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L28: Panelize is a free, open-source Chrome and Microsoft Edge extension that sends one prompt—along with images or docu
> L38: Send one prompt from the unified input bar to up to 12 selected panels at once—chosen from 14 built-in providers (1
> L116: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "Manho/Panelize 星数(近 17 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-26", "2026-12-27", "2026-12-30", "2027-01-01"]
    y-axis "stars" 80 --> 105
    line [82, 83, 85, 86, 88, 89, 90, 91, 93, 95, 97, 98, 100, 101, 102, 103, 103]
```

2026-12-03 82 → 2027-01-01 103（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `13dd6aeb4fd7` · [字段定义](../../DATASET.md)*
