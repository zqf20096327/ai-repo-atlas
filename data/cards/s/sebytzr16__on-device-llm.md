# sebytzr16/on-device-llm

⭐ 41 · Dart · NOASSERTION · 推送 2026-11-21 · [GitHub](https://github.com/sebytzr16/on-device-llm) · [官网](https://github.com/sebytzr16/on-device-llm/releases/latest) · 个人维护

**Android 与 Windows 上的本地离线 AI 助手应用**

基于 Flutter 与 llama.cpp 构建的本地 LLM 应用，运行 GGUF 模型（含模型目录、Hugging Face 搜索与任意 GGUF 导入），支持 CPU 或 GPU（CUDA/Vulkan/OpenCL）。功能包括本地聊天、多 agent 并行协作、带引用来源的联网检索、本地 RAG 文档问答、语音输入输出，以及图像与视频生成。Android 侧可运行 0.8B–4B 模型，PC 侧可运行 35B 级 MoE 模型。Windows 提供安装包或 ZIP，Android 提供 APK；模型下载后可在飞行模式下使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 运行 GGUF 模型，引擎为 llama.cpp，支持 CUDA/Vulkan/OpenCL
- 最多 4 个本地 agent 并行工作并由主模型合并结果
- 带逐句来源核验的联网检索与本地 RAG 知识库
- 本地 OpenAI/Anthropic 兼容 API 服务器，手机与 PC 配对

## 适用场景

- 在手机或 PC 上离线运行本地大模型聊天
- 在本地硬件上生成图像与视频
- 不依赖云端的语音对话与文档问答
- 多 agent 拆分并并行处理复杂任务

## 场景标签

`AI 助手` `文档问答` `图像生成` `视频生成` · 领域:对话与助手

## 证据(README 行号)

> L10: OnDevice LLM is a free, open-source **local LLM app** for **Android** and
> L11: **Windows**, built with Flutter on llama.cpp.
> L13: works in airplane mode, and is a private alternative to cloud chatbots such as

## 星数曲线

```mermaid
xychart-beta
    title "sebytzr16/on-device-llm 星数(近 20 点)"
    x-axis ["2026-11-08", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 16 --> 43
    line [18, 19, 20, 21, 22, 23, 24, 25, 28, 29, 31, 33, 34, 35, 36, 37, 38, 40, 41, 41]
```

2026-11-08 18 → 2026-12-08 41（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `977767c8dd1a` · [字段定义](../../DATASET.md)*
