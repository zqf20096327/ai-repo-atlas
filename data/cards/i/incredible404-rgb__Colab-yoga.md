# incredible404-rgb/Colab-yoga

⭐ 42 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/incredible404-rgb/Colab-yoga) · 个人维护 · 中文 README

**给个人用户的 Colab 付费 GPU 常驻管理台：唤醒/释放大模型实例**

运行于 Windows/macOS 系统托盘的桌面程序，管理 Google Colab 付费 GPU 上的大模型实例：唤醒、加载与切换模型、续时、释放，附余额与计费速率显示、保活进程和闲置自动关停。通过 Tailscale 把 Colab VM 上 llama-server 的 :8081 端口提供给网页对话、API 与本机 MCP 桥；对话流量不经本工具，它只负责实例与状态管理。模型清单来自姊妹项目 colab-gpu-llm-service 的导出文件；MCP 与 Magpie 为可选功能。提供免安装包与源码安装两种方式。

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

- 一键唤醒/释放 Colab 付费 GPU 实例，独立 keeper 进程保活与闲置自动关停
- 查看余额、计费速率、显存与各入口（网页/API/Magpie/MCP）连通状态
- 贴 Hugging Face 链接添加模型，标注 G4 显存放得下与否并推荐 GGUF 版本
- 提供 SKILL.md 技能供 Claude Code、Codex 等 agent 调用唤醒/释放/查余额

## 适用场景

- 在 Colab 付费 GPU 上跑自己的大模型并从本机访问
- 防止忘关 Colab 实例持续计费，闲置自动释放
- 通过 agent 技能让 AI 助手代管 GPU 实例的启停

## 场景标签

 · 领域:LLM 基础设施/云 GPU 管理

## 证据(README 行号)

> L7: 常驻系统托盘的 Colab GPU 管理台：一键唤醒、释放 Google Colab 付费 GPU 上的大模型实例，随时查看余额和各入口是否连通，没人用时自动关停。
> L9: 在 Google Colab 付费 GPU（默认 G4 · RTX PRO 6000 96 GB）上跑自己的大模型，并通过 Tailscale 把 llama-server :8081 提供给网页对话、Magpie 和本机 MCP 
> L116: skills/colab-yoga/SKILL.md 是给 Claude Code、Codex 等 agent 的技能：安装、绑定账号、唤醒 / 释放、查余额与模型、切换模型，花钱的动作会先向你确认。把 `skills/cola

## 星数曲线

```mermaid
xychart-beta
    title "incredible404-rgb/Colab-yoga 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-12-07", "2026-12-12", "2026-12-24"]
    y-axis "stars" 38 --> 44
    line [39, 40, 41, 43, 42, 42]
```

2026-11-25 39 → 2026-12-24 42（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `f687eb23d03c` · [字段定义](../../DATASET.md)*
