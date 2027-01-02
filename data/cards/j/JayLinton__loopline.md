# JayLinton/loopline

⭐ 7 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/JayLinton/loopline) · [官网](https://loopline.thelinai.com/) · 个人维护 · 中文 README

**BYOK 跨平台 AI 聊天客户端，同一对话内切换多模型**

基于 Tauri/WebView 的轻量桌面与移动端 AI 聊天客户端，用户自带各服务商 API Key 使用。支持 18 个官方服务商预设与自定义接口地址，兼容 OpenAI Chat Completions/Responses、Anthropic、Gemini 原生接口；提供消息分支切换模型、全局快捷键快速提问、WebDAV 跨设备同步、本地加密存储与用量统计。Windows 安装包 6.48 MiB，Android APK 661 KiB，依赖系统 WebView，无需注册账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 18 个服务商预设，支持 OpenAI/Anthropic/Gemini 原生接口
- 从任意消息新建分支切换模型，逐版对照并收藏回答
- 全局快捷键快速提问窗口与系统托盘常驻
- 聊天记录与 API Key 本机加密，支持 WebDAV 同步（不上传密钥）

## 适用场景

- 用自己的 API Key 在电脑和手机上与多个模型对话
- 写文档时用快捷键快速向 AI 提问并把对话转回主窗口
- 同一问题切换不同模型对比回答
- 通过 WebDAV 在两台电脑间继续同一对话

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6:  轻量、精致的跨平台 AI 客户端。用自己的 API Key，在同一段对话里自由切换模型。
> L43: 1. 在 **设置 → 模型服务商** 选择 18 个官方预设之一，或填写自定义地址。
> L45: 3. 在聊天顶部选择模型。支持 OpenAI Chat Completions、Responses、Anthropic 和 Gemini 原生接口。联网搜索和文件输入取决于模型、服务商及账户权限，费用由服务商收取。

## 星数曲线

```mermaid
xychart-beta
    title "JayLinton/loopline 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `2d3404fe2d37` · [字段定义](../../DATASET.md)*
