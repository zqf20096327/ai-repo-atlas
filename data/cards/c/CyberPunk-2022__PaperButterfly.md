# CyberPunk-2022/PaperButterfly

⭐ 6 · Kotlin · MIT · 推送 2026-12-11 · [GitHub](https://github.com/CyberPunk-2022/PaperButterfly) · [官网](https://github.com/CyberPunk-2022/PaperButterfly/releases) · 个人维护 · 中文 README

**BYOK 的 iOS/Android 原生 AI 聊天客户端，支持交互卡片与自定义角色**

开源的原生移动端聊天客户端：SwiftUI（iOS）与 Kotlin/Jetpack Compose（Android）双端实现，直连用户自备的 OpenAI 或 Anthropic 兼容 API，无需部署服务端。核心功能包括生成式界面（图表、表单、交互棋盘）、按角色配置人设/故事/模型的角色聊天、原生联网搜索与图片引用、视觉问答与图片/视频生成、配置在双端间导入导出。数据与 API 密钥存储在设备本地（SwiftData/Room、Keychain/Keystore）。提供签名 Android APK，iOS 需从源码构建，最低要求 iOS 18 与 Android 8.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 生成式界面：回复转为可交互图表与表单，表单值回传对话
- 角色系统：每角色独立人设、故事背景、开场白与模型
- 内置 DeepSeek、火山方舟、智谱、百炼、千帆、OpenAI、Anthropic 预设端点
- 配置导出/导入覆盖 iOS 与 Android，API 密钥本地加密存储

## 适用场景

- 用自己付费的 API key 在手机上和多个模型对话
- 创建有独立人设和故事背景的角色进行角色扮演聊天
- 在聊天中获得可交互的图表与练习表单
- 拍照提问、联网搜索并查看带引用来源的回答

## 场景标签

`聊天机器人` `图像生成` `视频生成` · 领域:对话与助手

## 证据(README 行号)

> L9: - **Generative UI:** Turn replies into interactive charts and forms in regular chats. Submit a form to send its valu
> L11: - **Bring your own API:** Connect a service that uses the OpenAI or Anthropic API format. No PaperButterfly server 
> L27: For custom Base URLs, choose OpenAI Chat Completions or Anthropic Messages to match your provider. Presets are avai

## 星数曲线

```mermaid
xychart-beta
    title "CyberPunk-2022/PaperButterfly 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-10 6 → 2026-12-12 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `ad12754c546a` · [字段定义](../../DATASET.md)*
