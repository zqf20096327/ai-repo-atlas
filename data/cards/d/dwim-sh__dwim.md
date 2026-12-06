# dwim-sh/dwim

⭐ 55 · Rust · MIT · 推送 2026-12-05 · [GitHub](https://github.com/dwim-sh/dwim) · [官网](https://dwim.sh) · 个人维护

**本地优先可控的终端编码 agent，自带模型与引擎**

用 Rust 编写的单一程序，将编码 agent、模型与推理引擎整合在一起：默认在本地运行 Inkling-2-Mini（26B/3.4B 激活），无需 API key、数据不出机器；也可将 session 切到 OpenRouter 等云端或自建 llama.cpp/vLLM 服务器。模型约 17.6 GB，首次使用时下载到 Hugging Face 缓存，需 32 GiB 内存。agent 不经确认直接运行 shell 命令，README 建议在沙箱/容器/虚拟机中使用。亦可被 Claude Code、Codex 等主 agent 通过 skills 委派为子 agent，按任务文件逐步执行并自审提交。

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

- agent、模型、推理引擎合于一个 Rust 程序，本地默认运行
- session 可在本地与云（OpenRouter/Vercel AI Gateway）间移动且不丢对话
- 支持 Metal、CUDA 或 Vulkan 后端，含性能基准命令 --bench
- 提供 /dwim plan 与 /dwim do 子 agent 工作流，按任务文件逐步执行并审阅提交

## 适用场景

- 在本地离线环境下用终端 agent 修改代码
- 把重活委派给自己的 GPU，让主 agent 专注规划与审阅
- 在本地与云端模型间按需切换同一会话

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L7: **A coding agent that you control.**
> L9: The agent, the model, and the engine that runs it, in one Rust program.
> L10: Local by default: no API key, no cloud, and nothing leaves your machine

## 星数曲线

```mermaid
xychart-beta
    title "dwim-sh/dwim 星数(近 12 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-25", "2026-11-29", "2026-12-02", "2026-12-06"]
    y-axis "stars" 31 --> 57
    line [33, 35, 36, 37, 38, 41, 44, 49, 52, 53, 54, 55]
```

2026-11-08 33 → 2026-12-06 55（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `68b8242ba5fb` · [字段定义](../../DATASET.md)*
