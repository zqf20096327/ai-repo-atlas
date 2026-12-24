# Ilhe8l/eva

⭐ 10 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/Ilhe8l/eva) · 个人维护

**本地运行的个人语音助手：语音对话+自写技能+操作需审批**

运行在终端中的个人语音/文本助手，基于 Deep Agents 与 LangGraph 构建。用户可与她语音或文字对话，她能读写文件、执行 shell 命令（有副作用的操作需用户逐条批准）、维护 Markdown 日记、后台运行长任务、并在缺少能力时自己编写技能脚本。语音链路由 faster-whisper 识别、Kokoro 合成、LM Studio 提供本地模型。需要 Linux、Python 3.12 与 uv；纯文本模式可在 Python 3.13 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音与文字双通道对话，faster-whisper 识别 + Kokoro 语音合成
- 本地模型运行：LM Studio 服务模型，可替换为 llama-server 或 Ollama
- 有副作用的命令默认等待用户批准（y/n/a），支持自主模式开关
- 自我扩展：为自己编写新技能，经 diff 审批与测试通过后修改自身代码

## 适用场景

- 在本地电脑上用语音指挥助手整理文件、跑脚本
- 让助手后台执行长任务并中途插话修正
- 想要一个所有操作可审批、数据留在本机的桌面助手

## 场景标签

`AI 助手` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: **A personal voice assistant that lives on your computer.**
> L18: abilities. Everything with side effects asks you first. She runs locally:
> L130: Eva is a Deep Agents

## 星数曲线

```mermaid
xychart-beta
    title "Ilhe8l/eva 星数(近 4 点)"
    x-axis ["2026-10-18", "2026-11-10", "2026-12-21", "2026-12-24"]
    y-axis "stars" 7 --> 11
    line [8, 9, 10, 10]
```

2026-10-18 8 → 2026-12-24 10（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `b859c3a45810` · [字段定义](../../DATASET.md)*
