# youssofal/MTPLX

⭐ 3,075 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/youssofal/MTPLX) · [官网](https://mtplx.com) · 个人维护

**Apple Silicon 上的本地 LLM 推理引擎：Mac 应用+CLI+API**

面向 Apple Silicon（M1-M5，macOS 14+）的本地大模型运行工具，以 C++ 与 Metal 自研引擎实现多 token 预测（MTP）加速，配拒绝采样与残差校正保持输出无损。提供 Mac 应用、mtplx CLI、OpenAI 与 Anthropic 兼容 API 三种形态；模型按 Bare Speed / Optimized Speed / Optimized Quality 三档打包，可按内存选型，M1/M2 有专属 FP16 构建。一键启动 Claude Code、Codex、OpenCode 等编码 agent，支持多个 agent 共享与图片输入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 token 预测（MTP）加速，默认无损、可切换 S-Mode
- Mac 应用、CLI、OpenAI/Anthropic 兼容 API 三种提供形式
- 模型按内存分三档打包，应用按芯片与内存自动推荐
- 一键启动多个编码 agent 并支持截图输入

## 适用场景

- 在没有云 API 的 Mac 上本地运行 Qwen/Mistral 系列模型
- 给 Claude Code、Codex 等编码 agent 接本地模型后端
- 按本机内存选择速度或质量优先的模型打包

## 场景标签

`推理引擎` `模型网关` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L11: **MTPLX runs large language models on your own Mac, quickly and without giving up quality.** It is a free, open-sou
> L17: MTPLX is the project that brought this to the Mac. It runs on an engine of its own, written in C++ and Metal.
> L37: Claude Code, Codex, OpenCode, Pi and Hermes start from the app with one click. Anything else that speaks the OpenAI

## 星数曲线

```mermaid
xychart-beta
    title "youssofal/MTPLX 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 2843 --> 3096
    line [2864, 2872, 2882, 2893, 2914, 2960, 2970, 2981, 2998, 3010, 3019, 3022, 3025, 3028, 3029, 3035, 3041, 3044, 3049, 3054, 3056, 3057, 3060, 3063, 3067, 3072, 3075]
```

2026-12-01 2,864 → 2026-12-31 3,075（+211）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `9e0f877e1275` · [字段定义](../../DATASET.md)*
