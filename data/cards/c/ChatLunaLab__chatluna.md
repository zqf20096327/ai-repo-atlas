# ChatLunaLab/chatluna

⭐ 453 · TypeScript · AGPL-3.0 · 推送 2026-12-02 · [GitHub](https://github.com/ChatLunaLab/chatluna) · [官网](https://chatluna.chat) · 组织维护 · 中文 README

**Koishi 平台的多模型 LLM 聊天机器人插件**

基于 Koishi 框架与 LangChain 构建的机器人插件，为 QQ、Telegram 等聊天平台提供大语言模型对话服务。接入十余个模型平台（OpenAI、Gemini、Claude、Deepseek、通义千问、Ollama 等），支持聊天、浏览、Agent 三种模式，提供 yaml 配置的人格预设系统、多格式输出（文本/语音/图像）、上下文记忆、速率限制、黑名单与内容审核。部署方式为在 Koishi 中直接安装插件；二次开发需克隆源码并构建。项目声明自身不直接提供生成式 AI 服务，需使用者自备模型 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持十余个模型平台的官方 API 或自搭建 API 接入
- 三种模式：聊天、浏览、Agent，支持 MCP 协议客户端
- yaml 人格预设系统与多格式输出（文本/语音/图像/混合）
- 速率限制、黑名单与基于 Koishi 审核服务的内容审核

## 适用场景

- 在 QQ、Telegram 等平台部署可切换多模型的聊天机器人
- 通过 yaml 预设自定义机器人人格并按需切换
- 为机器人接入网络搜索（Google/Bing/DuckDuckGo/Tavily）能力
- 基于源码进行 Koishi 插件二次开发

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7: _多平台模型接入，可扩展，多种输出格式，提供大语言模型聊天服务的机器人插件。_
> L25: * 🚀 高度可扩展（基于 LangChain 和 Koishi API）
> L57: 我们目前支持以下模型/平台：

## 星数曲线

```mermaid
xychart-beta
    title "ChatLunaLab/chatluna 星数(近 8 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-28", "2026-12-09", "2026-12-15", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 448 --> 454
    line [449, 450, 449, 450, 451, 452, 453, 453]
```

2026-11-24 449 → 2026-12-23 453（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `884ca49b3a96` · [字段定义](../../DATASET.md)*
