# dwim-sh/dwim

⭐ 57 · Rust · MIT · 推送 2026-12-14 · [GitHub](https://github.com/dwim-sh/dwim) · [官网](https://dwim.sh) · 个人维护

**本地优先的可控编码 Agent：Rust 单程序含推理引擎**

用 Rust 编写的命令行编码 Agent，将 agent 框架与本地推理引擎合并为一个程序，默认在本机运行推理，无需 API key 且数据不出本机；需要时可切换到 OpenRouter、AI Gateway 等云端主机或自建 llama.cpp/vLLM 服务器，会话可在本地与云端间迁移而不丢失对话。首次使用时下载 17.6 GB 模型到 Hugging Face 缓存，需 32 GiB 内存。因会直接执行 shell 命令，README 建议在沙箱或虚拟机中运行。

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

- 本地默认推理：Inkling-2-Mini（26B 参数、3.4B 激活）运行于 Metal、CUDA 或 Vulkan
- 支持云端主机（OpenRouter、Vercel AI Gateway）与自建 llama.cpp/vLLM 服务器
- 会话可在本机与云端之间移动而不丢失对话
- 执行命令前不询问，README 建议在容器或虚拟机中运行

## 适用场景

- 在本地离线环境下用自然语言完成代码修改与探索
- 同一会话在本地与云端模型间切换使用
- 在项目目录中让模型读文件、执行命令并回答问题

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **A coding agent you control.**
> L9: The harness and local inference engine, in one Rust program. Local by
> L10: default — no API key and nothing leaves your machine. Cloud on demand to
> L66: Run `dwim` in a project directory. It opens a shell: type what you want, and

## 星数曲线

```mermaid
xychart-beta
    title "dwim-sh/dwim 星数(近 10 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-23", "2026-11-25", "2026-11-29", "2026-12-02", "2026-12-06", "2026-12-12", "2026-12-16", "2026-12-18"]
    y-axis "stars" 40 --> 58
    line [41, 44, 49, 52, 53, 54, 55, 56, 57, 57]
```

2026-11-19 41 → 2026-12-18 57（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `463911a03c96` · [字段定义](../../DATASET.md)*
