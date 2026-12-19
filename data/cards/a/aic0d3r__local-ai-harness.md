# aic0d3r/local-ai-harness

⭐ 49 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/aic0d3r/local-ai-harness) · [官网](https://aic0d3r.github.io/local-ai-harness/) · 个人维护

**按 GPU 自动装本地 LLM 引擎并为编码 agent 调参的编排工具**

面向本地 LLM 环境的编排脚本：setup 探测硬件与实时 prefill/decode 速度，安装选定引擎并自动调整编码 agent 的上下文大小、输出上限、采样参数等配置；支持引擎间一键切换、升级自测失败回滚与性能降速标记。支持并行 pi 子代理流、语义搜索、token 压缩、taint-gate 审批，并通过桥接服务器把本地引擎暴露给 Claude Code、Codex CLI、OpenCode、Aider 等客户端。安装依赖 git clone 与 uv，Windows 为 beta（PowerShell 脚本），macOS 仅连接模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- setup 探测硬件与速度后自动安装并调参引擎，切换/升级/回滚一键完成
- 并行 pi 子代理流，实测 8 流解码 368.7 t/s（2.69x）
- 桥接服务将本地引擎转换为 Anthropic Messages / Responses / OpenAI 兼容接口供多客户端使用
- taint-gate：agent 读取外部内容后，危险 shell/网络操作需显式批准

## 适用场景

- 为 Strix Halo / NVIDIA / AMD 本地硬件一键装好最快的 LLM 引擎
- 让 Claude Code、Codex CLI、Aider 等编码 agent 接入本地模型
- 并行运行多个 agent 任务做代码库审查与文件检索
- 引擎升级时自动自测并在失败时回滚

## 场景标签

`模型网关` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L33: solves the engine and agent layers together.
> L73: Run `./harness use <engine>` or `./harness config` to swap among twelve local engines (CIRU, halogen, osmos, Strata
> L81: Use pi directly, drive Claude Code, Codex CLI, OpenCode, or Aider over `./harness serve`, or connect from desktop a

## 星数曲线

```mermaid
xychart-beta
    title "aic0d3r/local-ai-harness 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-29", "2026-12-02", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19"]
    y-axis "stars" 37 --> 50
    line [38, 39, 40, 43, 44, 46, 48, 49]
```

2026-11-20 38 → 2026-12-19 49（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `0d785c253a62` · [字段定义](../../DATASET.md)*
