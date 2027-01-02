# doctarock/local-ai-home-assistant

⭐ 23 · JavaScript · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/doctarock/local-ai-home-assistant) · [官网](https://derek.net.au) · 个人维护

**自托管的本地模型 AI 助手，可接入 Home Assistant 控制设备**

Nova 是运行在本机、使用本地模型的自托管 AI 助手与操作器：Web 控制面板、任务队列（请求转为可暂停/应答的任务）、Docker 沙箱工具执行、语音交互与 3D 头像。架构上它是 Genesis Runtime 之上的参考应用，自身引擎由插件构成，默认插件含记忆、基于 Qdrant 的文档检索、密钥管理和模型接入（Ollama 等）；Home Assistant 等能力来自外部 Genesis 插件库。前置要求 Node.js 20+、Docker、Ollama；当前版本为 alpha，不兼容 1.x 数据，GPL v3 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 队列优先的任务模式：请求可跟踪、暂停、应答或停止
- 工具在受限 Docker 容器中沙箱执行
- 多模型并用：小模型负责对话、大模型执行任务
- 基于 Qdrant 的文档索引检索，嵌入模型可自选

## 适用场景

- 在本地局域网内用自然语言控制 Home Assistant 设备
- 让本地模型通过沙箱工具自动执行文件、邮件、日历等任务
- 对本地文档建立索引并检索问答
- 体验带语音与 3D 头像的本地 AI 操作器

## 场景标签

`AI 助手` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L5: Nova is a self-hosted AI assistant and operator that runs on your own machine with local models. It has a web contro
> L60: - **Queue-first tasks:** requests become tasks you can follow, pause, answer or stop.

## 星数曲线

```mermaid
xychart-beta
    title "doctarock/local-ai-home-assistant 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-25", "2026-12-26", "2026-12-31", "2027-01-02"]
    y-axis "stars" 19 --> 24
    line [20, 21, 22, 23, 23]
```

2026-12-04 20 → 2027-01-02 23（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `89d6f0098bcb` · [字段定义](../../DATASET.md)*
