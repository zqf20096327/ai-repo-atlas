# CavemanMakeDo/tdeck-agents

⭐ 3 · C++ · GPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/CavemanMakeDo/tdeck-agents) · [官网](https://cavemanmakedo.github.io/tdeck-agents/) · 个人维护

**把 LilyGO T-Deck 变成局域网内 AI Agent 口袋终端**

由个人开发者 CavemanMakeDo 维护的独立项目，分固件与中继两部分：T-Deck（ESP32-S3）负责显示聊天、键盘输入与按住说话，用户自有计算机上的 Python 中继保存会话、调用语音识别与合成，并转发到用户已运行的模型后端。支持最多六个 agent，各自颜色与语音；配对采用一次性 6 位码与可撤销令牌。需自备 T-Deck 硬件、Linux/macOS 中继机（Python 3.10+）与 2.4 GHz Wi-Fi，聊天模型自备。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- T-Deck 上最多六个 agent，按住 trackball 语音输入（≤20 秒）
- 中继支持任意 OpenAI 兼容 chat API 与自持会话的 agent 框架
- 语音识别走 Wyoming faster-whisper 或 OpenAI 兼容转写接口，语音合成走 OpenAI 兼容 speech 接口
- 浏览器网页烧录固件，setup 向导与 doctor 自检，systemd 服务或 Docker 运行

## 适用场景

- 在家里局域网内用自己的本地模型随时与多个 AI agent 文字或语音对话
- 把吃灰的 T-Deck（原本刷 Meshtastic）改成 agent 终端
- 家庭实验室中通过自定义 Python handler 接入 Home Assistant 等自有代码

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L10: **Turn a LilyGO T-Deck into a pocket terminal for your own AI agents.** Type on the little
> L17: It runs entirely on your network. The deck talks to a small relay on a computer you own, and the
> L66: - **Any OpenAI-compatible chat API**, with or without an API key (read from the environment, never

## 星数曲线

```mermaid
xychart-beta
    title "CavemanMakeDo/tdeck-agents 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e9b5cf60f40c` · [字段定义](../../DATASET.md)*
