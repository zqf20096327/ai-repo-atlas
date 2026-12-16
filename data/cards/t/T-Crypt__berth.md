# T-Crypt/berth

⭐ 314 · Go · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/T-Crypt/berth) · [官网](https://t-crypt.github.io/berth/) · 个人维护

**单机 GPU 租约管理器：让模型服务、游戏、渲染轮流用卡**

用 Go 编写的单二进制 GPU 资源管理器：程序通过 berth run、网关或 ComfyUI API 申请租约，守护进程按优先级排队，排空持有者并等待驱动报告显存释放后才授予下一张卡。支持游戏检测、RAM 驻留换卡、模型下载校验、本地 Web UI 与 Prometheus 指标。限制：只管单机 1-8 卡，非集群调度器；Linux+NVIDIA 是受支持路径，AMD/Windows/多卡为实验性，Intel/Apple 不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 按优先级排队的 GPU 租约机制，等待驱动报告显存空闲后授予
- 自动读取 llama.cpp、Ollama、vLLM、ComfyUI 等引擎的默认端口
- 网关将多引擎聚合到一个 OpenAI 兼容端口
- berth skill install 让 Claude Code 等 agent 学习申请租约

## 适用场景

- 在一台工作站上让模型服务、ComfyUI 与游戏互不挤占显存
- 多个推理引擎共享一块 GPU 时避免 OOM 崩溃
- 通过本地网关统一访问多个自托管模型引擎

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: Berth makes your GPU programs take turns. A model server, a ComfyUI workflow, a game and a
> L104: - `berth gateway` puts every engine behind one OpenAI-compatible port. Name a model and Berth starts its engine, w
> L147: - `berth skill install` teaches Claude Code, Codex, OpenCode, Hermes Agent and other agents to lease the card.

## 星数曲线

```mermaid
xychart-beta
    title "T-Crypt/berth 星数(近 15 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-25", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 297 --> 314
    line [298, 299, 300, 301, 302, 303, 304, 305, 306, 308, 310, 311, 310, 312, 313]
```

2026-11-17 298 → 2026-12-16 313（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `e320abd0118c` · [字段定义](../../DATASET.md)*
