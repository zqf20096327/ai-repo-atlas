# cgisky1980/ai00-x-engine

⭐ 4 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/cgisky1980/ai00-x-engine) · 组织维护 · 中文 README

**纯 Rust 的本地 GGUF 推理引擎，提供 OpenAI 兼容服务与 Web Console**

Ai00-X Engine 是一个纯 Rust 单可执行文件的本地 GGUF 推理引擎，原生加载 RWKV-7、Qwen 系列等 20+ 架构，支持 MoE 专家调度、视觉理解、ASR/TTS 语音与 GUI 检测/OCR。内置 OpenAI/Anthropic 兼容 HTTP 服务（/v1/chat/completions、/v1/asr、/v1/tts 等）与随二进制分发的 Web Console，覆盖对话测试、模型下载管理、语音演示等页面。CUDA 内核经 NVRTC 运行时编译，无 CUDA 编译链时回退 Vulkan 或 CPU。提供 Windows/Linux Release 压缩包与 cargo 源码构建，并产出可复用的 ai00_engine Rust 库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单可执行文件提供 OpenAI/Anthropic 兼容服务与 Web Console
- 原生加载 RWKV-7 GGUF，支持 int8 Tensor Core IMMA 批量解码
- 覆盖 20+ 架构，MoE 专家缓存与 CPU/GPU 混合专家放置
- ASR/TTS、视觉理解与 gui-parse GUI 检测/OCR 子命令

## 适用场景

- 在本地 Windows/Linux 运行 RWKV-7 或 Qwen 系列模型推理
- 给本地应用提供 OpenAI 兼容的聊天/语音/向量接口
- 下载管理 GGUF 模型并查看吞吐与显存占用
- 以 Rust 库形式将推理引擎嵌入桌面客户端

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L17: **免费、开源、完全本地。** Ai00-X Engine 是 Ai00-X 自研的纯 Rust GGUF 推理引擎：原生加载 **RWKV-7**、**Qwen 系列** 与 20+ 主流架构（MoE 专家模型、混合线性注意力、
> L31: |**OpenAI 兼容**|即插即用|`/v1/chat/completions`（流式 / 非流式）、`/v1/models`、Anthropic 形状 `/v1/messages`、MCP 工具调用、前缀缓存、`--para

## 星数曲线

```mermaid
xychart-beta
    title "cgisky1980/ai00-x-engine 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2027-01-01 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `fc40bc3bd3e3` · [字段定义](../../DATASET.md)*
