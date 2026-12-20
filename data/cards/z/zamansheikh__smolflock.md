# zamansheikh/smolflock

⭐ 22 · Dart · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/zamansheikh/smolflock) · [官网](https://smolflock.zamansheikh.com) · 个人维护

**把你的手机和电脑组成私有 AI 集群，聊天与批量处理**

用 Dart 编写的开源分布式本地 AI 系统：将用户自己的手机与电脑组成 P2P 集群运行小型语言模型，提供聊天、摘要、翻译、分类、抽取等任务。设备自动发现并按租约机制分派任务，设备掉线后任务由其他设备接管；支持多个"专家"模型组成团队协同。模型通过 OpenAI chat API 兼容服务器（llama.cpp/Ollama）或 Mac 内置模型接入。无订阅、无账号、无数据中心，数据经 X25519/ChaCha20-Poly1305 加密传输。提供 Mac/Windows/Android/Linux 安装包及命令行工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多设备 P2P 组网，任务按租约分派，设备掉线自动接管
- 支持摘要/翻译/分类/抽取等批处理任务拆分分发
- 通过 OpenAI chat API 兼容服务器接入模型（llama.cpp/Ollama/Mac 内置）
- 端到端加密（X25519 + ChaCha20-Poly1305），支持自建中继

## 适用场景

- 在无网络环境下用本地设备与 AI 聊天
- 批量处理大量文档摘要或评论标注
- 让家中闲置手机参与 AI 任务分摊
- 在无云服务依赖的条件下做文本翻译与信息抽取

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L18: **SmolFlock is AI that belongs to you.** Chat with it, and give it big piles of
> L19: work. It runs on your own phones and computers, and they help each other: your phone
> L162: smolflock run summarize letters/*.txt --out summaries.jsonl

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `51a3fd1a6ba4` · [字段定义](../../DATASET.md)*
