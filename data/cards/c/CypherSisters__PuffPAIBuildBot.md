# CypherSisters/PuffPAIBuildBot

⭐ 21 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/CypherSisters/PuffPAIBuildBot) · [官网](https://www.puffpai.com) · 组织维护

**在本机搭建私人 AI 助手的构建器**

在用户自己的电脑上构建私人 AI bot 的工具：用自然语言描述需求，Toolsmith 查找现成的应用、书籍与服务并给出一个构建计划，任何操作需用户确认。底层是共享的 Core（Vault、Brain、Bridge 三个区域与七个 agent），其余以包形式扩展，HomeBot 是其上的完整 persona。本地 Ollama 运行模型，数据不出本机；仅 Toolsmith 可选使用云模型并有 $5 上限。支持 Windows/Linux/Mac/Jetson，各平台完成度不同（Mac 尚未经真人使用）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自然语言描述需求，Toolsmith 生成构建计划，操作需用户确认
- 本地模型运行（Ollama），数据默认不出本机
- 离线语音输入：Vosk 语音转文本 + Piper 朗读，CPU 上运行
- Core + 包结构，可多 bot 共存并共享一个 Ollama

## 适用场景

- 在自己的电脑上搭建不联网的私人 AI 助手
- 语音对话控制本机 bot（美式英语）
- 在家庭网络内配对其他设备访问同一 bot
- 完全离线环境下的更新与部署（zip + SHA-256 校验）

## 场景标签

`AI 助手` `推理引擎` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L7: BuildBot makes your own AI bot on your own computer. Say what you want in your own words. Toolsmith looks for ready-
> L9: The brain runs on your computer, on a model you pick. Nothing leaves your computer without your consent.

## 星数曲线

```mermaid
xychart-beta
    title "CypherSisters/PuffPAIBuildBot 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-25", "2026-11-29", "2026-12-02", "2026-12-20"]
    y-axis "stars" 17 --> 22
    line [18, 19, 20, 21, 21]
```

2026-11-21 18 → 2026-12-20 21（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `1e630e78d329` · [字段定义](../../DATASET.md)*
