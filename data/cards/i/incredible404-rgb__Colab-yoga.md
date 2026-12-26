# incredible404-rgb/Colab-yoga

⭐ 42 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/incredible404-rgb/Colab-yoga) · 个人维护 · 中文 README

**管理 Colab 付费 GPU 大模型实例的常驻托盘工具**

运行在 Windows/macOS 本机的系统托盘应用，负责管理 Google Colab 付费 GPU 上的大模型实例：一键唤醒、加载与切换模型、续时、释放，显示余额按批次到期推算、按推理/加载/闲置拆分的实扣账单，以及网页/API/Magpie/MCP 各入口连通状态。模型本身由配套的 colab-gpu-llm-service 项目部署（原生支持 llama.cpp 与 Strata 引擎），服务通过 Tailscale 暴露；管理台自身不参与对话流量，含闲置看门狗、抢机器循环、独立保活进程与给 agent 用的 SKILL.md。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键唤醒/加载/续时/释放 Colab 付费 GPU 实例，闲置自动关停
- 按到账分批的余额到期推算与推理/准备加载/闲置三段账单拆分
- 原生支持 llama.cpp 与 Strata 双引擎，通过 Tailscale 暴露 /v1 API 与 MCP 桥
- 提供给 Claude Code、Codex 等 agent 使用的 SKILL.md 技能

## 适用场景

- 在 Colab 付费 GPU 上跑自己的大模型并控制花费
- 没人用时自动释放 GPU 实例避免闲置计费
- 通过 Tailscale 在本机网页/API/MCP 访问云端模型
- 让 Claude Code 等 agent 代为安装、唤醒和管理实例

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: 在 Google Colab 付费 GPU（默认 G4 · RTX PRO 6000 96 GB）上跑自己的大模型（原生支持 `llama.cpp` 与 `Strata` 双引擎），并通过 Tailscale 把 `:8081` 服
> L57: 两种方式，都不依赖任何别的软件的安装目录；运行时的 Python 和依赖由 Colab-yoga 自己带。支持 **Windows 10/11 x64** 与 **macOS 13+ Apple Silicon (`darwin-

## 星数曲线

```mermaid
xychart-beta
    title "incredible404-rgb/Colab-yoga 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-07", "2026-12-12", "2026-12-26"]
    y-axis "stars" 39 --> 44
    line [40, 41, 43, 42, 42]
```

2026-11-27 40 → 2026-12-26 42（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `ca03d1f85816` · [字段定义](../../DATASET.md)*
