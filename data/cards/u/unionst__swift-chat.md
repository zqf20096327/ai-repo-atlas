# unionst/swift-chat

⭐ 54 · Swift · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/unionst/swift-chat) · [官网](https://unionst.com/swiftchat) · 组织维护

**iOS SwiftUI 聊天界面组件：用于消息应用与 AI 助手界面**

一个 SwiftUI 聊天 UI 库（以闭源二进制分发），为 iOS 应用提供 iMessage 风格的消息界面：气泡、输入指示器、已读回执、表情回应、图片/文件附件、群聊、分页加载等；通过 `.chatStyle(.assistant)` 修饰符切换为 ChatGPT 式助手布局，内置流式 Markdown 回复、工具调用状态行、建议气泡与轮次控制。库内不含模型与网络层，Agent 逻辑由使用方实现；要求 iOS 18+、Xcode 26.1+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 SwiftUI 视图提供 iMessage 风格消息界面（气泡、回执、Tapback、附件）
- `.chatStyle(.assistant)` 切换为助手布局：流式 Markdown、工具调用状态行、建议气泡
- 库内无模型与网络依赖，消息模型由使用方提供
- 提供面向 Claude Code/Cursor 等客户端的 agent skill（npx skills add）

## 适用场景

- 为 iOS 应用添加消息/客服聊天界面
- 为 AI Agent 应用构建 ChatGPT 式对话界面
- 需要已读回执、回应、附件等完整消息交互的应用

## 场景标签

 · 领域:移动开发/UI 组件库

## 证据(README 行号)

> L9: Swift Chat is a drop-in SwiftUI chat UI for iOS, for messaging apps and for AI agents. Hand it your messages and it 
> L11: It is also the chat an agent lives in. One modifier, `.chatStyle(.assistant)`, turns the same view into the layout 
> L108: That is the screen in the second recording at the top. Swift Chat has no model or network inside it, so the agent 

## 星数曲线

```mermaid
xychart-beta
    title "unionst/swift-chat 星数(近 12 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-15", "2026-11-20", "2026-11-23", "2026-11-30", "2026-12-02"]
    y-axis "stars" 39 --> 55
    line [41, 42, 43, 44, 40, 47, 48, 49, 50, 52, 53, 54]
```

2026-10-30 41 → 2026-12-02 54（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `b789d03145d2` · [字段定义](../../DATASET.md)*
