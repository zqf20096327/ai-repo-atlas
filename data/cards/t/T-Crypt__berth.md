# T-Crypt/berth

⭐ 306 · Go · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/T-Crypt/berth) · [官网](https://t-crypt.github.io/berth/) · 个人维护

**给本地 AI 用户管理 GPU 显卡租约与冲突的资源管理器**

用 Go 编写的单二进制 GPU 资源管理器：让聊天模型、图像管线、游戏等程序按租约轮流使用显卡，避免同时加载导致 OOM 崩溃。通过 berthd 守护进程按优先级排队请求、卸载持有者、等驱动显示显存释放后再授权；提供 OpenAI 兼容网关按需启动引擎、RAM 驻留（cuda-checkpoint）、显卡排期、模型下载校验、Steam 游戏抢占等功能。支持 Linux（Windows 实验性），声明为 alpha（v0.6.1）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 按优先级排队的 GPU 租约机制（hold/foreground/interactive/batch）
- 一个 OpenAI 兼容网关端口，按需启动/卸载引擎并代理 ComfyUI 工作流
- 通过 cuda-checkpoint 将任意引擎驻留 RAM，减少重载
- 读取并识别 llama.cpp、Ollama、vLLM、SGLang、LM Studio 等默认端口上的引擎

## 适用场景

- 一台显卡上轮流跑聊天模型与 ComfyUI 而互不崩溃
- 玩游戏时自动卸载 AI 引擎、退出后恢复
- 给 agent 提供统一 API 端点按需调度本地模型

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: Berth makes the programs on your PC take turns with the GPU's memory, so they stop crashing each
> L47: Use both. llama-swap swaps the models it starts from its own config, on demand. Berth governs
> L132: - **`berth gateway`**: one OpenAI-compatible port. Name a model and Berth starts its engine,

## 星数曲线

```mermaid
xychart-beta
    title "T-Crypt/berth 星数(近 17 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-25", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-07"]
    y-axis "stars" 138 --> 321
    line [153, 290, 291, 292, 294, 295, 296, 297, 298, 299, 300, 301, 302, 303, 304, 305, 306]
```

2026-11-07 153 → 2026-12-07 306（+153）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `9ac09e2182d3` · [字段定义](../../DATASET.md)*
