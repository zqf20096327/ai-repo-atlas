# Quartermaster-Labs/Quartermaster

⭐ 40 · Go · MIT · 推送 2026-12-20 · [GitHub](https://github.com/Quartermaster-Labs/Quartermaster) · [官网](https://quartermaster-labs.github.io/Quartermaster/) · 组织维护

**家庭本地 AI 推理平台：自动算参数、按显存调度并热切换模型**

Quartermaster 是本地一体化推理编排平台：指向模型文件夹后读取 GGUF 头部，按架构计算 KV cache、GPU offload、CPU-MoE 分层等参数并对照实际空闲显存做加载规划，按需在多个推理服务器之间热切换，统一暴露 OpenAI 与 Anthropic 兼容 API。自带聊天前端，提供网页搜索、图像生成、语音、音乐与 3D 生成等功能，按用户登录区分。本体不运行模型，编排 llama-server、vLLM、stable-diffusion.cpp、whisper.cpp 等后端并在闲置时关闭。单 Go 二进制加一个 YAML 文件，源自 llama-swap 的 fork。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 GGUF 头部按架构自动计算参数，适配实际空闲显存
- 统一 OpenAI 与 Anthropic 兼容 API，按需热切换模型
- 自带聊天前端：网页搜索、图像、语音、音乐与 3D 生成
- 后端从上游 GitHub releases 自动安装，也可指向自编译二进制

## 适用场景

- 在家庭 GPU 上一站式运行聊天、图像与语音模型
- 不想为每个模型手写显存与参数配置
- 多人共用一台本地模型服务器并各自登录
- 用 Strata 后端运行超出显存的 MoE 模型

## 场景标签

`推理引擎` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L13: Quartermaster is an all-in-one local inference platform. Point it at your models folder: it works
> L21: It is a single Go binary and one YAML file. It does not run models itself: it orchestrates the
> L22: inference servers you already trust (llama-server, Strata, stable-diffusion.cpp, whisper.cpp,

## 星数曲线

```mermaid
xychart-beta
    title "Quartermaster-Labs/Quartermaster 星数(近 7 点)"
    x-axis ["2026-11-23", "2026-12-03", "2026-12-06", "2026-12-13", "2026-12-16", "2026-12-21", "2026-12-22"]
    y-axis "stars" 34 --> 41
    line [35, 36, 37, 38, 39, 40, 40]
```

2026-11-23 35 → 2026-12-22 40（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c8f814284d8f` · [字段定义](../../DATASET.md)*
