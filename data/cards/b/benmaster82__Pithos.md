# benmaster82/Pithos

⭐ 82 · C · MIT · 推送 2026-12-31 · [GitHub](https://github.com/benmaster82/Pithos) · [官网](https://benmaster82.github.io/Pithos/) · 个人维护

**面向个人用户的零依赖 C 语言本地 LFM2 系列模型推理引擎**

用 C11 从零实现、构建期无外部库的本地推理引擎，运行 Liquid AI LFM2/LFM2.5/LFM3 架构的 GGUF 模型，另实验性支持 Qwen、Inkling 2 Mini、MiniCPM5 等。单可执行文件内含终端聊天、OpenAI 兼容 HTTP 服务器、Pandora 网页 agent、终端 agent 与语音输入输出。CPU 用 AVX2/NEON 整数内核，GPU 可选 OpenCL/D3D12/Vulkan 后端，支持超出内存的模型从磁盘流式读取专家权重。提供 Windows/Linux/macOS 预编译二进制，Xbox 开发者模式下可运行。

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

- C11 无依赖实现，单可执行文件含聊天、服务器、网页 agent、终端 agent 与语音
- OpenAI 兼容 API：chat、audio 与 embeddings 端点
- 专家权重从磁盘流式读取，可在 16 GB 内存运行 13.5 GB 模型
- 可选 OpenCL / Direct3D 12 / Vulkan GPU 加速，并支持 Xbox 主机运行

## 适用场景

- 在普通笔记本上本地运行 LFM2.5 模型聊天
- 局域网内自建 OpenAI 兼容 API 服务
- 让终端 agent 读写文件、跑命令完成编码任务
- 在 Xbox 主机上给家庭网络提供语音助手服务

## 场景标签

`推理引擎` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L41: Pithos is an inference engine written from scratch in C11 with **no dependencies**: no external
> L80: - OpenAI-compatible HTTP server with prompt reuse across turns, also after a restart.
> L133: build\pithos.exe --server                  OpenAI-compatible API + web interface

## 星数曲线

```mermaid
xychart-beta
    title "benmaster82/Pithos 星数(近 16 点)"
    x-axis ["2026-12-02", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 57 --> 84
    line [59, 60, 62, 66, 69, 70, 71, 72, 74, 75, 76, 77, 78, 81, 82, 82]
```

2026-12-02 59 → 2027-01-01 82（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `d1e148f12cac` · [字段定义](../../DATASET.md)*
