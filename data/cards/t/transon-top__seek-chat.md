# transon-top/seek-chat

⭐ 3 · Dart · MIT · 推送 2026-12-04 · [GitHub](https://github.com/transon-top/seek-chat) · 个人维护 · 中文 README

**Android 上的 DeepSeek 聊天客户端：自备 API Key、无遥测**

基于 Flutter 的 Android 端 DeepSeek 聊天客户端，v1 固定使用 deepseek-flash 模型。功能覆盖流式对话（停止/重生成/编辑提示词/分支切换/自动标题）、Markdown 与代码高亮与数学与 Mermaid 渲染、联网搜索与深度思考开关及引用来源、图片和多种文档附件、按住说话语音输入与朗读、会话抽屉管理、本地 drift/SQLite 持久化与 ZIP 导入导出，API key 仅存于安全存储。面向想自备 API Key 在手机上使用 DeepSeek 的个人用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 流式对话与分支切换、自动标题等会话管理
- 联网搜索/深度思考独立开关，引用来源与工具时间线
- 图片与 PDF/Word/PPT 等附件输入，语音按住说话与朗读
- API key 仅存安全存储，本地 SQLite 持久化，ZIP 导入导出

## 适用场景

- 用自己的 DeepSeek API Key 在 Android 手机上聊天
- 需要联网搜索并查看引用来源的问答
- 本地保存并导出导入聊天记录

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7: A Flutter DeepSeek chat client for Android. v1 uses the fixed model
> L22: - **Chat**: streaming replies, stop, regenerate, edit prompt, continue, branch

## 星数曲线

```mermaid
xychart-beta
    title "transon-top/seek-chat 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `ecbc574ba1e2` · [字段定义](../../DATASET.md)*
