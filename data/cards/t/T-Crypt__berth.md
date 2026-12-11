# T-Crypt/berth

⭐ 310 · Go · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/T-Crypt/berth) · [官网](https://t-crypt.github.io/berth/) · 个人维护

**给本机 GPU 程序排队的轻量级资源管理器：谁用卡、何时用**

用 Go 编写的单二进制 GPU 资源管理器：模型服务器、ComfyUI、游戏、渲染程序通过 lease（租约）轮流使用显卡，berthd 守护进程按 hold/foreground/interactive/batch 优先级排队，在 GPU 驱动报告显存空闲后才授予下一租约。支持 llama.cpp、Ollama、vLLM、SGLang、ComfyUI 等引擎的默认端口识别，提供 OpenAI 兼容网关（preview）、内存驻留加速切换、模型下载与校验、Prometheus 指标、agent 技能接入。状态为 alpha，Linux+NVIDIA 为支持平台，Windows/AMD 为实验性，Intel/Apple 不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 按优先级队列授予 GPU 租约，仅凭驱动显存读数授予
- 识别默认端口上的 llama.cpp、Ollama、vLLM、SGLang、ComfyUI 等 11 种引擎
- OpenAI 兼容网关统一调度所有引擎，引擎可驻留 RAM 加速切换
- berth skill install 让 Claude Code 等 agent 申请显卡租约

## 适用场景

- 单卡上同时跑模型服务和 ComfyUI，避免显存挤爆
- 玩游戏或渲染时自动暂停 AI 引擎，退出后恢复
- 让多个 AI agent 按时间表预约显卡时段

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: Berth makes your GPU programs take turns. A model server, a ComfyUI workflow, a game and a
> L66: - Berth puts ComfyUI, Ollama, vLLM, games and desktop apps in the same queue.
> L90: - Games take the card while you play. Berth drains AI engines until you quit.

## 星数曲线

```mermaid
xychart-beta
    title "T-Crypt/berth 星数(近 16 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-25", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 293 --> 311
    line [294, 295, 296, 297, 298, 299, 300, 301, 302, 303, 304, 305, 306, 308, 310, 310]
```

2026-11-12 294 → 2026-12-11 310（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `cefecc305e44` · [字段定义](../../DATASET.md)*
