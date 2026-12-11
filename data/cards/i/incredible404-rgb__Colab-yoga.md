# incredible404-rgb/Colab-yoga

⭐ 43 · Python · Apache-2.0 · 推送 2026-11-21 · [GitHub](https://github.com/incredible404-rgb/Colab-yoga) · 个人维护 · 中文 README

**给 Colab 付费 GPU 用户的管理台：唤醒、保活、自动释放大模型实例**

常驻系统托盘/菜单栏的桌面管理台，管理运行在 Google Colab 付费 GPU 上的大模型实例：唤醒与释放实例、加载与切换模型、续时、显示余额与计费速率、监控网页/API/MCP 入口连通性，并按闲置时间自动关停计费实例。模型服务由 llama-server 在 Colab VM 上提供，对话流量经 Tailscale 直达、不经过本工具；模型清单与部署脚本来自外部 colab-gpu-llm-service 项目，不装它也能唤醒和保活实例但没有模型可加载。提供 Windows/macOS 免安装包与源码安装两种方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键唤醒/释放 Colab 付费 GPU 实例，独立 keeper 进程保活与闲置自动关停（默认 30 分钟）
- 显示余额、计费速率、显存与推理槽位，托盘图标提示计费状态
- 本机 MCP 桥自动启动/恢复/安全关闭，仅监听本机地址
- 提供面向 Claude Code、Codex 等 agent 的 SKILL.md 技能

## 适用场景

- 在 Colab 付费 GPU 上跑自己的大模型并控制成本
- 担心忘记关实例被持续计费，需要闲置自动释放
- 通过 Tailscale 在网页、API 和 MCP 中使用同一模型实例

## 场景标签

 · 领域:GPU/LLM 基础设施管理

## 证据(README 行号)

> L9: 在 Google Colab 付费 GPU（默认 G4 · RTX PRO 6000 96 GB）上跑自己的大模型，并通过 Tailscale 把 llama-server :8081 提供给网页对话、Magpie 和本机 MCP 
> L114: skills/colab-yoga/SKILL.md 是给 Claude Code、Codex 等 agent 的技能：安装、绑定账号、唤醒 / 释放、查余额与模型、切换模型，花钱的动作会先向你确认。把 `skills/cola

## 星数曲线

```mermaid
xychart-beta
    title "incredible404-rgb/Colab-yoga 星数(近 12 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-26", "2026-11-29", "2026-12-07", "2026-12-11"]
    y-axis "stars" 10 --> 46
    line [13, 30, 31, 32, 35, 37, 38, 39, 40, 41, 43, 43]
```

2026-11-12 13 → 2026-12-11 43（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `a595b23ae91b` · [字段定义](../../DATASET.md)*
