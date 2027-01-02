# fjenn/antichat

⭐ 15 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/fjenn/antichat) · 个人维护

**iPhone/Android 上离线运行的私密本地 LLM 聊天应用**

基于 React Native 的手机端聊天应用，从 PocketPal AI 分叉而来，模型以 GGUF 文件在设备上经 llama.cpp/llama.rn 推理，无账号、无订阅、离线可用。应用启动时测量设备可用内存，按已签名的模型目录逐级下选适配模型；提供流式回答、历史记录与生物识别锁、设备端语音听写、可选联网搜索以及通过 Composio/MCP 接入 Gmail、Notion 等连接器。iOS 需 Xcode 从源码构建，Android 提供 APK 构建脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型在手机本地运行，离线可聊天、检索历史与听写
- 启动时按实测内存自动选择适配模型并标注 Runs great / Runs OK / Too large
- 通过 Composio 或自建 MCP 服务器接入 Gmail、Calendar、Notion，写入前先询问
- MIT 许可，从 PocketPal AI 分叉并保留上游补丁清单

## 适用场景

- 在手机上不联网使用本地大模型对话
- 不希望聊天记录上传到云端的使用场景
- 为 Gmail、Notion 等已连接应用做本地 AI 辅助操作

## 场景标签

`聊天机器人` `AI 助手` `推理引擎` `模型量化` · 领域:对话与助手

## 证据(README 行号)

> L3: **A free, private ChatGPT-style AI that runs on your phone, iPhone and Android.**
> L35: Models are GGUF files run by llama.cpp through

## 星数曲线

```mermaid
xychart-beta
    title "fjenn/antichat 星数(近 10 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-25", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 17
    line [4, 6, 9, 10, 12, 13, 14, 15, 16, 16]
```

2026-12-17 4 → 2027-01-02 16（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `76a41aa2a53b` · [字段定义](../../DATASET.md)*
