# nikolicfi/Flick

⭐ 3 · Swift · 推送 2026-12-04 · [GitHub](https://github.com/nikolicfi/Flick) · 个人维护

**MacBook Touch Bar 上的 AI 聊天机器人，带原生聊天窗口**

原生 macOS 应用，提供两种界面：接管 Touch Bar 的全局聊天条（任意应用内输入问题、流式翻页阅读、一键复制回答，无需辅助功能权限）与 SwiftUI 聊天窗口（Markdown 渲染、文件附件、历史侧栏）。用户粘贴自己的 Gemini/OpenAI/Anthropic API key，应用按 key 前缀自动识别提供商，无中间服务器、无账号订阅。纯 Swift 编写，无第三方依赖。需 macOS 13+ 与 Xcode 构建；Touch Bar 功能仅限带 Touch Bar 的 MacBook Pro，且依赖私有 API，未来 macOS 更新可能失效。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 系统级 Touch Bar 聊天：任意应用内输入、流式分页、一键复制，无需 Accessibility 权限
- Bring your own key：按 API key 前缀自动选择 Gemini/OpenAI/Anthropic
- 聊天窗口支持文件附件（5 个/条，10 MB/个）、历史侧栏与拖拽排序
- API key 存于 macOS Keychain，无遥测、无分析、聊天记录仅存本地

## 适用场景

- 工作中在任意应用里快速向 AI 提问并复制答案，不切换窗口
- 用自己的 API key 接入 Gemini/OpenAI/Anthropic 进行聊天
- 在带 Touch Bar 的 MacBook Pro 上把闲置 Touch Bar 利用起来

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L16: 1. **A Touch Bar chatbot.** Flick takes over the Touch Bar in *every* app. Type a question, it appears on the strip
> L19: It is written in Swift with no third-party packages. It talks directly to the AI provider of your choice with **you
> L87: ## Bring your own model

## 星数曲线

```mermaid
xychart-beta
    title "nikolicfi/Flick 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-19"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-19 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `4c54a5e31187` · [字段定义](../../DATASET.md)*
