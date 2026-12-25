# cpohagwu/clickytabs

⭐ 3 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/cpohagwu/clickytabs) · 个人维护

**驻留 Chrome 标签页的语音助手：开口问答、指点、记笔记并代办操作**

由 Manifest V3 Chrome 扩展与自托管 Python 后端组成：按住按键向当前页面提问，后端接收截图与页面元素地图，生成语音回答并同步驱动指针指向、便签书写、3D 模型展示、沙箱动画场景与浏览器内任务执行。模型可全本地（通过 Ollama，无 API key）或接云端（Anthropic、Deepgram、ElevenLabs），按硬件档位预设模型。不可逆操作前有代码级确认门。Docker 部署，需 Chrome 120+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音回答同步驱动指针指向、便签与 3D 模型（内置 256 个模型）
- local/cloud/hybrid 三种模型档位，本地路径经 Ollama 无需 API key
- 浏览器任务在用户自己标签页执行，锁定已允许站点，不可逆操作前代码级确认
- 实验性 speech-to-speech 引擎（本地 llama.cpp / 云端 OpenAI realtime）

## 适用场景

- 边浏览网页边语音提问，让助手指出页面上的答案位置
- 在阅读技术文档时让助手生成 3D 演示或动画讲解
- 让助手在已登录的网站里代为筛选、点击、下单等操作

## 场景标签

`语音 Agent` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  A voice companion that lives in your Chrome tab.
> L20: It runs on your own machine. Use open models through Ollama with no API keys at all, plug in
> L241: - **Browser tasks** run in your own tab. The backend's tab agent asks the agent model for one JSON action at a tim

## 星数曲线

```mermaid
xychart-beta
    title "cpohagwu/clickytabs 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `242c7b064a51` · [字段定义](../../DATASET.md)*
