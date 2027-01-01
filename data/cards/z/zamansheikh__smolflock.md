# zamansheikh/smolflock

⭐ 18 · Dart · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/zamansheikh/smolflock) · [官网](https://smolflock.zamansheikh.com) · 个人维护

**把手机与电脑组成 P2P 集群，本地私有运行小模型**

开源（Apache 2.0）的 Dart 应用，让用户在自己的手机和电脑上运行小型语言模型：设备在局域网自动互相发现，任务拆分成小作业分发、带租约恢复、结果校验重试，支持聊天、摘要、翻译、分类、抽取等技能，并可组建多专家模型团队。提供 Mac/Windows/Linux/Android 安装包与 Flutter 源码构建，命令行经 OpenAI 兼容 API 接入 llama.cpp/Ollama 等本地服务器。无账号、无订阅，数据留在自有设备；加密设计尚未独立审计，模型小可能输出错误事实。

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

- 设备间 P2P 分发作业：租约、故障恢复、坏答案重试
- 支持摘要/翻译/分类/抽取技能与多专家模型团队
- 兼容 OpenAI chat API 的本地服务器（llama.cpp/Ollama）及 Mac 内置模型
- 提供 Mac/Windows/Linux/Android 安装包与 dart 命令行工具

## 适用场景

- 在没有互联网的环境下用手机本地聊天
- 把一批文档摘要/翻译/标注任务分给家里多台设备
- 让家中学过/诊所等场景用已有设备运行私有 AI

## 场景标签

`推理引擎` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L20: **SmolFlock is AI that belongs to you.** Chat with it, and give it big piles of
> L21: work. It runs on your own phones and computers, and they help each other: your phone
> L138: **3. Lend a model.** Use any server with the OpenAI chat API, such as llama.cpp or

## 星数曲线

```mermaid
xychart-beta
    title "zamansheikh/smolflock 星数(近 10 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 6 --> 24
    line [7, 15, 20, 23, 22, 21, 20, 19, 18, 18]
```

2026-12-14 7 → 2027-01-01 18（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `26221d54cc7c` · [字段定义](../../DATASET.md)*
