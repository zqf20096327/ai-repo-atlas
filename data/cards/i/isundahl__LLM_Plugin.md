# isundahl/LLM_Plugin

⭐ 10 · C++ · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/isundahl/LLM_Plugin) · [官网](https://github.com/isundahl/LLM_Plugin/releases) · 个人维护

**UE5 离线本地 LLM/语音插件：构建可对话 NPC**

面向 Unreal Engine 5 的 `LocalMultimodalLLM` 插件，在 Win64 本地运行推理，提供 LLM、语音识别、语音合成、角色记忆、对话路由与受约束工具调用，用于构建可与玩家及彼此对话的离线语音 NPC。提供 Blueprint API、C++ 源码、Starter 下载包（含 Gemma 4 E2B、Parakeet v3、Pocket TTS 与 CPU/Vulkan 运行时）、可选 MetaHuman 桥接与可选 CUDA 12 加速覆盖层。仅支持 UE 5.8/5.9 的 Win64，模型权重随 Starter 下载分发而不入 Git。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 本地离线运行 LLM、STT、TTS 与角色记忆，含对话路由与受约束工具调用
- Blueprint API 与 C++ 源码，附 Starter Core 下载包（3.27 GiB，CPU/Vulkan）
- 可选 MetaHuman Audio Live Link 桥接与可选 CUDA 12 加速
- 为编码 agent 提供 AGENTS.md 与 llms.txt 集成说明

## 适用场景

- 在 UE5 游戏中创建可与玩家对话的离线语音 NPC
- 让多个 NPC 之间自动完成对话交互
- 为生成的 MetaHuman 角色接入本地语音对话能力

## 场景标签

`语音合成` `语音识别` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L5: Build offline, voiced NPCs that can talk to the player and each other.
> L12: plugin: native Win64 inference runtimes, C++ source, Blueprint-facing APIs,

## 星数曲线

```mermaid
xychart-beta
    title "isundahl/LLM_Plugin 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `7fcdb0574010` · [字段定义](../../DATASET.md)*
