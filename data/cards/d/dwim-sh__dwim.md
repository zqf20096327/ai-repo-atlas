# dwim-sh/dwim

⭐ 55 · Rust · MIT · 推送 2026-12-06 · [GitHub](https://github.com/dwim-sh/dwim) · [官网](https://dwim.sh) · 个人维护

**本地优先的可控编码 agent：Rust 单程序含推理引擎**

dwim 将 agent harness 与本地推理引擎合于一个 Rust 程序，默认在本机运行、无需 API key，也可按需切换到 OpenRouter、Vercel AI Gateway 等托管或自建 llama.cpp/vLLM 服务器，会话在本机与云端间迁移且保留对话。默认模型 Inkling-2-Mini（26B 参数、激活 3.4B），支持 Metal/CUDA/Vulkan，需 32 GiB 内存，模型约 17.6 GB 首次使用时下载。README 提示 agent 会执行 shell 命令，建议在沙箱中运行，并给出与 OpenCode 在 SWE-bench Verified Mini 上的单次运行对比数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- harness 与本地推理引擎合一的 Rust 单程序，本地默认无 API key
- Inkling-2-Mini 支持 Metal、CUDA、Vulkan 三种后端
- 会话可在本机、云托管与自建 llama.cpp/vLLM 服务器间迁移
- dwim --bench 可在本机测量提示读取与回复生成速度

## 适用场景

- 在本地离线环境下用终端 agent 读写代码、执行命令
- 同一会话在本机与云端推理之间切换
- 用自建 llama.cpp/vLLM 服务器运行 Inkling 2 或 Qwen3.8

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **A coding agent you control.**
> L9: The harness and local inference engine, in one Rust program. Local by
> L63: Run `dwim` in a project directory. It opens a shell: type what you want, and

## 星数曲线

```mermaid
xychart-beta
    title "dwim-sh/dwim 星数(近 13 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-25", "2026-11-29", "2026-12-02", "2026-12-06", "2026-12-08"]
    y-axis "stars" 31 --> 57
    line [33, 35, 36, 37, 38, 41, 44, 49, 52, 53, 54, 55, 55]
```

2026-11-08 33 → 2026-12-08 55（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `e7f1949ce0d0` · [字段定义](../../DATASET.md)*
