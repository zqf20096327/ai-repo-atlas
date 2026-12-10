# Arkaya-Labs/Larch

⭐ 7 · Rust · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/Arkaya-Labs/Larch) · [官网](www.larch-engine.com/) · 组织维护

**本地 GPU 上的多并发 LLM 推理引擎，带桌面应用与 OpenAI 兼容 API**

在自有 GPU 上运行 GGUF 模型的本地推理服务，单卡同时服务多路聊天与 agent 任务，支持长文档问答并给出已核对的引用。提供桌面应用、CLI 与 HTTP API，安装器按 GPU 选型并推荐匹配内存的模型，下载文件经签名列表校验。模型全部本地运行，仅下载模型或使用联网工具时访问网络。当前支持 Llama/Mistral/Qwen 架构，AMD GPU 与 CPU 路径处于预览或低优先状态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单卡并发服务 8-16 路聊天，附带基准数据与可复现方法
- 桌面应用、CLI（larch chat）与 OpenAI 兼容 HTTP API 三种形态
- 长文档问答并输出带引用的回答
- 安装文件经签名列表校验，支持 NVIDIA/Apple silicon/AMD

## 适用场景

- 在自有 GPU 上离线运行本地大模型
- 一台机器同时服务多个聊天与 agent 任务
- 对长文档提问并获得带引用的回答
- 本地 OpenAI 兼容 API 接入现有工具链

## 场景标签

`推理引擎` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L4: Larch runs GGUF language models on your own computer. It serves many chats from one graphics card,
> L5: reads long documents and answers with quotes it has checked, and comes with a desktop app and an
> L6: agent. The model runs on your machine. Larch only goes online when you download a model or use a

## 星数曲线

```mermaid
xychart-beta
    title "Arkaya-Labs/Larch 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-12-06", "2026-12-09", "2026-12-10"]
    y-axis "stars" 2 --> 8
    line [3, 6, 7, 7]
```

2026-11-29 3 → 2026-12-10 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `32aca12d823e` · [字段定义](../../DATASET.md)*
