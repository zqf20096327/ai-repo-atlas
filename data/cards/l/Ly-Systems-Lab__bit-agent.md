# Ly-Systems-Lab/bit-agent

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/Ly-Systems-Lab/bit-agent) · 组织维护 · 中文 README

**本地优先的个人 AI 伙伴：聊天、记忆、控制端侧设备**

bit-agent 是一个本地优先的聊天与工具调用 Agent，核心在 app/core/edge_app.py，提供终端 CLI 和企业微信/飞书/Slack 聊天平台桥两个入口。内置人格层、基于 memory.json 的长期记忆（关键词 top-k 注入，无需 embedding）、上下文预算裁剪、可选联网搜索（博查/SearXNG/Tavily）与可选 RAGBox 外置记忆。通过 MQTT 协议接入可编程端侧设备，内置 P4 平板、曼波小车、平衡小车三台参考实现，工具集固定、无 shell 与文件读写能力，设备指令由代码白名单校验。依赖 Python 3.11+ 与 Ollama。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 Ollama 主线 + 云端 OpenAI 兼容副线，/model 切换探测且同会话继续
- 长期记忆 memory.json 单真源 + 可选 RAGBox 外置记忆只读检索
- MQTT 信封协议接入任意可编程设备，代码白名单校验指令
- 护栏机制：模糊指代反问、口头假完成强制重试、不伪造结果

## 适用场景

- 用终端或企业微信/飞书/Slack 陪聊并记住个人偏好
- 通过对话控制家里的平板、小车等 MQTT 设备
- 离线本地模型环境下使用带记忆的私人助手

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L16: > bit-agent 是一个轻量、本地优先的**聊天 + 工具调用 Agent 伙伴**：
> L34: |🗂️ **长期记忆**|`data/memory.json` 单真源；`/memory add/forget/search/clear confirm` 管理；聊天里明确说「记住…」由 `remember` 工具写入，只口头回复
> L37: |🎮 **多设备控制**|通过 MQTT 接入任意可联网、可编程的端侧设备（按信封应答即可），**不绑定具体设备**。内置三台日常真实在用的最小闭环参考实现：P4 平板（音乐 / 小智 / 回桌面）、曼波小车（露一手 / 转圈 /

## 星数曲线

```mermaid
xychart-beta
    title "Ly-Systems-Lab/bit-agent 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-23 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `2c92a387637b` · [字段定义](../../DATASET.md)*
