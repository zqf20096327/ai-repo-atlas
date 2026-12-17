# Quartermaster-Labs/Quartermaster

⭐ 39 · Go · MIT · 推送 2026-12-15 · [GitHub](https://github.com/Quartermaster-Labs/Quartermaster) · [官网](https://quartermaster-labs.github.io/Quartermaster/) · 组织维护

**家庭本地 AI 推理编排平台：按显存自动配参并热切换模型**

以单个 Go 二进制加一个 YAML 文件部署的本地推理编排平台：读取 GGUF 头部按架构计算 KV 缓存、GPU offload 与 CPU-MoE 分割，按实测空闲显存做加载规划，并在一个 OpenAI/Anthropic 兼容 API 后热切换模型。本身不运行模型，编排 llama-server、vLLM、stable-diffusion.cpp 等推理服务器，闲置时回收。内置带逐人登录的聊天前端，覆盖网页搜索、图像生成、语音、音乐与决策模型页面。自述是 llama-swap 的分支后独立发展，不回合并上游。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 GGUF 头部按架构自动计算上下文、KV 缓存与 MoE 放置参数
- 基于实测空闲显存的加载规划，权重/缓存/计算缓冲分项估算
- 单一 OpenAI/Anthropic 兼容端点下的按需模型热切换
- 内置聊天应用：网页搜索、图像/视频生成、语音、音乐、决策模型

## 适用场景

- 在家用一块 GPU 上运行聊天、图像与语音模型并供全家用登录访问
- 免去为每个模型手写显存与上下文参数配置
- 在同一端口下切换文本/图像/音频模型而无需手动启停

## 场景标签

`推理引擎` `图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L13: Quartermaster is an all-in-one local inference platform. Point it at your models folder: it works
> L21: It is a single Go binary and one YAML file. It does not run models itself: it orchestrates the

## 星数曲线

```mermaid
xychart-beta
    title "Quartermaster-Labs/Quartermaster 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-12-03", "2026-12-06", "2026-12-13", "2026-12-16", "2026-12-17"]
    y-axis "stars" 32 --> 40
    line [33, 35, 36, 37, 38, 39, 39]
```

2026-11-18 33 → 2026-12-17 39（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `5c83f8932ea0` · [字段定义](../../DATASET.md)*
