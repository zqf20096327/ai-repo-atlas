# Veloresearch/kinetic

⭐ 310 · Rust · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/Veloresearch/kinetic) · [官网](https://veloresearch.com/research/kinetic) · 组织维护

**在本机运行 GGUF 模型的 Rust 推理引擎，含 CLI 与 API**

Rust 编写的本地 AI 推理引擎，读取 llama.cpp 格式的 GGUF 文件，单一二进制覆盖 CPU 与 NVIDIA（CUDA）、AMD/Intel（Vulkan）、Apple（Metal）GPU。提供 kinetic pull/chat/serve 等命令、终端主屏幕与 OpenAI 风格 HTTP API，支持 speculative decoding（RAD-1）、Warm Start 提示缓存、Zero Wait 边输入边处理、多请求共享权重等机制，并声明输出与普通解码逐 token 一致。当前为 beta（0.1.x），模型家族覆盖仍在向 0.2 扩展。面向想在个人电脑上运行 LLM 的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单二进制支持 CPU 与 NVIDIA/AMD/Intel/Apple GPU，读取 GGUF 文件
- RAD-1 精确投机解码与 Warm Start 提示缓存等加速机制，声明不改变输出
- 可复用 Ollama、LM Studio、Hugging Face 缓存中的已有模型
- 提供 kinetic serve 的 HTTP API 与 Docker 镜像构建文件

## 适用场景

- 在没有云端依赖的个人电脑上运行 GGUF 大语言模型对话
- 为本地模型提供 HTTP API 服务并支持多请求并发
- 从 llama.cpp 迁移，复用现有 GGUF 文件与命令行标志
- 在 6 GB 显存的笔记本 GPU 上运行量化模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: ### The open engine for running AI on your own computer.
> L5: Written in Rust. It reads GGUF files, the format llama.cpp uses, and runs the models it
> L255: With `kinetic serve model.gguf --parallel 4` (llama.cpp's `-np 4`), up to

## 星数曲线

```mermaid
xychart-beta
    title "Veloresearch/kinetic 星数(近 20 点)"
    x-axis ["2026-11-17", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 68 --> 332
    line [90, 91, 152, 246, 263, 270, 275, 276, 278, 280, 283, 284, 285, 286, 295, 303, 304, 305, 306, 310]
```

2026-11-17 90 → 2026-12-16 310（+220）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `61db2c1b8e7c` · [字段定义](../../DATASET.md)*
