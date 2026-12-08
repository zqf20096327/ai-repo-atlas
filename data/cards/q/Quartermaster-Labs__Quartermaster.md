# Quartermaster-Labs/Quartermaster

⭐ 37 · Go · MIT · 推送 2026-12-07 · [GitHub](https://github.com/Quartermaster-Labs/Quartermaster) · [官网](https://quartermaster-labs.github.io/Quartermaster/) · 组织维护

**家庭本地 AI 推理编排平台：自动算参数、按显存调度、热切换模型**

单 Go 二进制加一个 YAML 文件构成的本地推理编排平台：扫描模型文件夹，从 GGUF 头读取元数据，按架构计算上下文长度、GPU offload、CPU-MoE 分配与 KV-cache 大小，对照实际空闲显存决定加载方案，并在一个 OpenAI 与 Anthropic 兼容 API 后按需热切换模型（不自己跑模型，而是调度 llama-server、stable-diffusion.cpp、whisper.cpp、vLLM、TabbyAPI 等推理服务器，空闲时回收）。附带多用户登录的聊天前端，支持网页搜索、图像生成、语音、音乐生成与 Hugging Face 模型下载。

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

- 从 GGUF 头自动计算各架构的参数与显存预算，无需手写每模型配置
- 请求驱动热切换：自动换入/换出模型，KV-cache 可在换出后快照恢复
- 统一 OpenAI/Anthropic 兼容 API，覆盖文本、图像、TTS、转录、音乐后端
- 自带聊天应用：多用户登录、服务端历史、web_search/fetch_page 工具调用

## 适用场景

- 家用 GPU 上让全家通过手机/笔记本访问私有聊天、画图与语音服务
- 免去为每个新量化模型手写上下文、层数、KV-cache 等配置
- 在一张卡上让常驻小模型与按需大模型按规则共存
- 本地起一个 OpenAI 兼容端点给其他应用接入多模型

## 场景标签

`推理引擎` `图像生成` `语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L13: Quartermaster is an all-in-one local inference platform. Point it at your models folder: it works
> L21: It is a single Go binary and one YAML file. It does not run models itself: it orchestrates the
> L22: inference servers you already trust (llama-server, stable-diffusion.cpp, whisper.cpp, vLLM, TabbyAPI

## 星数曲线

```mermaid
xychart-beta
    title "Quartermaster-Labs/Quartermaster 星数(近 5 点)"
    x-axis ["2026-11-08", "2026-11-19", "2026-12-03", "2026-12-06", "2026-12-08"]
    y-axis "stars" 32 --> 38
    line [33, 35, 36, 37, 37]
```

2026-11-08 33 → 2026-12-08 37（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `bb996f8f759e` · [字段定义](../../DATASET.md)*
