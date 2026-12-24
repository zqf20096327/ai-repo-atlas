# incredible404-rgb/Colab-yoga

⭐ 42 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/incredible404-rgb/Colab-yoga) · 个人维护 · 中文 README

**给 Colab 付费 GPU 用户管理大模型实例的托盘管理台**

常驻系统托盘的 Google Colab GPU 管理工具：一键唤醒、加载/切换模型、续时、释放实例，展示余额到期批次、计费速率与显存用量，并通过 Tailscale 把 Colab 上的 llama-server :8080 端口暴露给网页对话、API 与本机 MCP 桥；实例按闲置时长自动释放，另有 keeper 进程与 Windows 计划任务保活。Colab-yoga 本身不承载对话，模型部署脚本位于另一仓库 colab-gpu-llm-service。提供 Windows/macOS 免安装包与源码安装脚本，附带给 agent 使用的 SKILL.md。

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

- 一键唤醒/加载/切换/释放 Colab 付费 GPU 实例，含闲置自动关停与保活
- 余额按到账批次推算最先到期金额与日均使用建议
- 通过 Tailscale 暴露 llama-server :8081，连通状态可视化
- 提供 Claude Code/Codex 等 agent 的技能目录（SKILL.md）

## 适用场景

- 在 Colab 付费 GPU 上跑自己的大模型并远程调用
- 防止 Colab 实例闲置时持续计费
- 在托盘随时查看余额与各入口连通状态
- 让 agent 代管唤醒/释放/查余额等操作

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: 常驻系统托盘的 Colab GPU 管理台：一键唤醒、释放 Google Colab 付费 GPU 上的大模型实例，随时查看余额和各入口是否连通，没人用时自动关停。
> L9: 在 Google Colab 付费 GPU（默认 G4 · RTX PRO 6000 96 GB）上跑自己的大模型，并通过 Tailscale 把 llama-server :8081 提供给网页对话、Magpie 和本机 MCP 
> L121: skills/colab-yoga/SKILL.md 是给 Claude Code、Codex 等 agent 的技能：安装、绑定账号、唤醒 / 释放、查余额与模型、切换模型，花钱的动作会先向你确认。把 `skills/cola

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ec350fe262d1` · [字段定义](../../DATASET.md)*
