# benmaster82/Pithos

⭐ 77 · C · MIT · 推送 2026-12-20 · [GitHub](https://github.com/benmaster82/Pithos) · [官网](https://benmaster82.github.io/Pithos/) · 个人维护

**本地 LLM 推理引擎：C11 无依赖单执行文件，含终端聊天、API 服务器与 Agent**

用 C11 从零编写、构建期无外部库的本地推理引擎，读取 GGUF 格式的 Liquid AI LFM2/LFM2.5/LFM3 系列 GGUF 模型（Qwen3.6、Qwen4、Inkling 2 Mini、d1 为实验性支持），提供终端聊天、OpenAI 兼容 HTTP 服务器、Pandora 网页 Agent、终端 Agent 与语音（LFM3-Audio-2B 转录/翻译/合成，18 种语言）。CPU 用 AVX2/NEON 内核推理，GPU 加速可选 OpenCL/Direct3D 12/Vulkan 后端；支持专家权重从磁盘流式读取以运行大于内存的模型；提供 Xbox One/Series S 开发者模式安装包。预编译二进制覆盖 Windows x64、Linux x64/ARM64，亦可源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单执行文件集成推理引擎、OpenAI 兼容服务器、网页与终端 Agent
- 无依赖 C11 实现，CPU AVX2/AVX/NEON 整数内核原位读取量化权重
- 可选 OpenCL / Direct3D 12 / Vulkan GPU 后端，--gpu auto 自动选择
- 专家流式读取（--stream-experts）使 13.5 GiB 模型可在 16 GB RAM 运行

## 适用场景

- 在没有外部依赖的环境里本地运行 LFM2.5 系列 GGUF 模型
- 局域网内提供 OpenAI 兼容的聊天与音频 API 服务
- 让终端 Agent 在项目目录里执行 shell 命令、修复代码并运行测试
- 在 Xbox 主机开发者模式上部署家庭网络推理服务器

## 场景标签

`推理引擎` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L39: Pithos is an inference engine written from scratch in C11 with **no dependencies**: no external
> L77: - OpenAI-compatible HTTP server with prompt reuse across turns, also after a restart.
> L83: - **Pandora**, a single-file web chat with an agent mode: web search, files, calculator and any

## 星数曲线

```mermaid
xychart-beta
    title "benmaster82/Pithos 星数(近 18 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23"]
    y-axis "stars" 43 --> 80
    line [46, 48, 51, 52, 53, 54, 59, 60, 62, 66, 69, 70, 71, 72, 74, 75, 76, 77]
```

2026-11-24 46 → 2026-12-23 77（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `7a54fdd761ad` · [字段定义](../../DATASET.md)*
