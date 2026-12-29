# jingangdidi/chatsong

⭐ 13 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/jingangdidi/chatsong) · 个人维护 · 中文 README

**单文件~10M可执行文件的LLM API聊天调用工具**

一个无需安装的单文件可执行程序，启动后通过浏览器访问本地服务，对接多种兼容 OpenAI 格式的 LLM API。功能包括对话中切换模型、网页搜索与 URL 读取、上传解析 zip/html/pdf 文件、问答记录导出为单个 HTML、token 统计与上下文消息数控制。支持内置文件系统工具、自定义外部工具与 MCP stdio 工具、plan mode、skills、Discord bot，v0.5.1 起支持 Qwen3-ASR 与 OmniVoice-TTS 语音功能。数据本地存储；语音功能需编译指定 features 或使用 CPU/Metal 推理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件 ~10M 可执行程序，无需安装，数据本地存储
- 统一对接多种 OpenAI 格式 API，同一对话可切换模型
- 支持内置/自定义/MCP stdio 工具、plan mode 与 skills
- 支持 Qwen3-ASR 与 OmniVoice-TTS（含语音克隆）

## 适用场景

- 下载一个可执行文件即可在本地与多家 LLM API 对话
- 通过配置文件接入自有模型端点或第三方 API
- 用 plan mode 和工具调用拆解执行复杂任务
- 局域网内在一台机器启动服务供其他设备访问

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6: **A lightweight(~10M), portable executable for invoking LLM with multi-API support - eliminating installation requir
> L25: - 📡 Support calling APIs compatible with the OpenAI format, such as Deepseek, Qwen, Z.AI GLM, and Moonshot Kimi
> L27: - 🔨 Support custom external tools and MCP stdio tools

## 星数曲线

```mermaid
xychart-beta
    title "jingangdidi/chatsong 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-11-30 13 → 2026-12-29 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `9896baee56af` · [字段定义](../../DATASET.md)*
