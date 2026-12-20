# zamansheikh/smolflock

⭐ 22 · Dart · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/zamansheikh/smolflock) · [官网](https://smolflock.zamansheikh.com) · 个人维护

**在自有手机与电脑上组网运行本地小模型，私密聊天与批量任务**

用 Dart 编写的分布式本地 AI 运行工具：将多台手机/电脑组成设备群，设备通过加入码自动发现并互相分工，聊天时由最强设备作答，批量工作被拆分为任务、按租约分发、失败重试。模型通过 OpenAI 兼容 API 接入 llama.cpp、Ollama 等服务器或 Mac 内置模型；数据经 X25519/ChaCha20-Poly1305 加密，可经中继跨互联网连接。提供 macOS/Windows/Android 安装包与命令行工具，README 注明加密设计尚未经独立审计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多设备组网分工：任务租约、设备掉线自动转移、技能随任务分发
- 聊天由最强设备作答，离线时本地模型可独立回答
- 通过 OpenAI 兼容 API 接入 llama.cpp/Ollama，支持 Mac Apple Intelligence 内置模型
- 提供 summarize/translate/classify/extract 等批量任务命令与自建中继

## 适用场景

- 在无网络环境下用手机本地模型进行私密对话
- 把上千条评论分类、摘要、翻译这类批量工作分给家里多台设备
- 在家庭、教室等已有硬件上运行 AI 而不依赖数据中心

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L123: **3. Lend a model.** Use any server with the OpenAI chat API, such as llama.cpp or
> L160:  Your files are split into small jobs, shared between devices, checked, and joined into a result. A bad answer or 

## 星数曲线

```mermaid
xychart-beta
    title "zamansheikh/smolflock 星数(近 6 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20"]
    y-axis "stars" 6 --> 24
    line [7, 15, 20, 23, 22, 22]
```

2026-12-14 7 → 2026-12-20 22（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `8a017d76d8fc` · [字段定义](../../DATASET.md)*
