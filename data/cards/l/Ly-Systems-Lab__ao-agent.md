# Ly-Systems-Lab/ao-agent

⭐ 7 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/Ly-Systems-Lab/ao-agent) · 个人维护 · 中文 README

**本地优先的个人 AI 伙伴：聊天、记忆与设备控制**

基于 Python 的轻量聊天 + 工具调用 Agent，定位为非工作向的日常陪伴伙伴。核心提供三个入口：终端 CLI、本机 Web 控制台与聊天平台桥（企业微信/飞书/Slack），共享同一套 Agent 层。模型可切换本地 Ollama 或云端 OpenAI 兼容接口，支持人格设定、长期记忆（关键词注入，无需 embedding）、可选联网搜索、外置记忆（RAGBox）、视觉识图与 MQTT 设备控制（默认关闭）。工具集固定，不含 shell 与文件读写。Android 提供预编译 APK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 Ollama 主线 + 云端 OpenAI 兼容副线，/model 切换且同一会话继续
- 长期记忆以 data/memory.json 为单真源，纯关键词 top-k 注入
- MQTT 信封协议接入任意可编程设备，默认关闭，支持 TLS 双向认证
- 上下文窗口可调（/model ctx），可选自动滚动摘要与 /compact 手动压缩

## 适用场景

- 在本机跑一个不依赖云端的日常聊天伙伴
- 通过企业微信/飞书/Slack 与自己的 AI 机器人对话
- 用 AI 控制 MQTT 接入的自制硬件设备
- 手机发图让本地或云端视觉模型识图

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L21: > **AO Agent（啊噢）** 是一个轻量、本地运行的**聊天 + 工具调用 Agent 伙伴**（模型可切换本地 Ollama 或云端 OpenAI 兼容接口），内置的 AI 伙伴叫 **比特 BiTe**：
> L26: > 一个核心（`app/core/edge_app.py`），三个入口：**终端 CLI**、**本机 Web 控制台** 与 **聊天平台桥（企业微信 / 飞书 / Slack）**。
> L44: |🎮 **多设备控制**|通过 MQTT 接入任意可联网、可编程的端侧设备（按信封应答即可），**不绑定具体设备**；**默认关闭**，填写 broker 配置并开启后才向模型暴露设备控制工具。参考实现与指令表见下文「设备控制协议

## 星数曲线

```mermaid
xychart-beta
    title "Ly-Systems-Lab/ao-agent 星数(近 4 点)"
    x-axis ["2026-12-27", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 8
    line [4, 6, 7, 7]
```

2026-12-27 4 → 2027-01-02 7（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `0181bff37e35` · [字段定义](../../DATASET.md)*
