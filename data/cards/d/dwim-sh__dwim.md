# dwim-sh/dwim

⭐ 68 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/dwim-sh/dwim) · [官网](https://dwim.sh) · 组织维护

**本地默认、可切换云端的终端编码 agent**

以单个 Rust 程序打包 agent 框架（harness）与本地推理引擎：用户在项目目录输入自然语言指令，模型读取文件、运行测试与命令并产出修复。默认本地推理，无需 API key、数据不出本机；也可将推理放到 OpenRouter 等云服务商或自建 llama.cpp/vLLM 服务器，会话可在本机与云端间迁移。提供四个模型（Inkling 2 Mini/Small、Qwen4-35B-A3B/Max）供 /model 切换，本地模型需 17.6 GB 存储、32 GiB 内存。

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

- 本地推理默认路径：无 API key、数据不离开本机
- 会话可在本机、云服务商（OpenRouter/Vercel AI Gateway）与自建服务器之间切换
- 交互式 shell 与单次命令两种模式，回复走 stdout 可重定向
- 内置 SWE-bench Verified Mini 基准结果与 --bench 自测命令

## 适用场景

- 在项目目录用自然语言让 agent 读代码、跑测试并修复 bug
- 离线或隐私受限环境下本地运行编码 agent
- 代码库摘要一次性输出到文件
- 在自建 llama.cpp/vLLM 服务器上运行 agent 会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  A coding agent you control.
> L7: The harness and local inference engine, in one Rust program. Local by
> L66: - **Runs on your machine by default.** Inkling-2-Mini, 26B parameters

## 星数曲线

```mermaid
xychart-beta
    title "dwim-sh/dwim 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-12", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 53 --> 68
    line [54, 55, 56, 57, 60, 61, 62, 63, 65, 66, 67, 67]
```

2026-12-03 54 → 2027-01-02 67（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `af3968aaa599` · [字段定义](../../DATASET.md)*
