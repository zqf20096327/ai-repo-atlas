# aic0d3r/local-ai-harness

⭐ 51 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/aic0d3r/local-ai-harness) · [官网](https://aic0d3r.github.io/local-ai-harness/) · 个人维护

**为本地 GPU 安装并调优 LLM 引擎、自动配置编码代理的工具**

通过交互式向导探测硬件与实时 prefill/decode 速度，安装并启动选定的本地推理引擎，同时按引擎和模型自动调整编码代理的上下文大小、输出上限、采样温度等参数。支持多引擎一键切换、升级自测失败自动回滚、多路并行子代理流、taint-gate 沙箱安全机制，并通过本地桥接服务向多种编码代理客户端提供 OpenAI/Anthropic 兼容接口。Linux 全功能，Windows 处于 beta，macOS 仅可连接已运行引擎。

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

- 一条命令切换引擎与模型并自动重新调优代理参数
- 并行子代理流：测量 GPU 可扩展流数并按需开启服务器槽位
- 引擎升级自测、失败回滚、>5% 速度下降标记
- taint-gate 沙箱执行外部内容触发的风险命令

## 适用场景

- 在 Strix Halo / NVIDIA / AMD 本地 GPU 上搭建编码代理的推理后端
- 在多个本地引擎间频繁切换而无需手动改代理配置
- 用 Claude Code、Codex CLI 等客户端接入本地模型

## 场景标签

`模型网关` `编码 Agent` `推理引擎` · 领域:Agent 开发

## 证据(README 行号)

> L35: solves the engine and agent layers together.
> L75: Run `./harness use <engine>` or `./harness config` to swap among twelve local engines (CIRU, halogen, osmos, Strata

## 星数曲线

```mermaid
xychart-beta
    title "aic0d3r/local-ai-harness 星数(近 13 点)"
    x-axis ["2026-11-26", "2026-11-29", "2026-12-02", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 37 --> 53
    line [38, 39, 40, 43, 44, 46, 48, 49, 50, 51, 52, 51, 51]
```

2026-11-26 38 → 2026-12-25 51（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `15ee5e2e8a43` · [字段定义](../../DATASET.md)*
