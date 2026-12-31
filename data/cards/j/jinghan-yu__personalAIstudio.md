# jinghan-yu/personalAIstudio

⭐ 5 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/jinghan-yu/personalAIstudio) · 个人维护 · 中文 README

**自托管三引擎 CLI 工作台：手机端监控与调度科研 AI 任务**

将本机已安装的 Antigravity (agy)、Codex、Claude Code 三种 CLI 包装为移动端 PWA 工作台：自动检测已装引擎并复用现有订阅（无需额外 API key），支持 iOS/桌面 Web Push 锁屏推送、零 token shell 定时巡检与线程绑定 AI 巡检、跨引擎共享的个人助理任务表、多用户文件系统隔离。需 macOS/Linux、Node.js ≥22 且至少一个已认证 CLI，git clone 后运行 install.sh 部署，HTTPS 经 Tailscale Serve 或 Cloudflare Tunnel 暴露。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一接入 agy/codex/claude 三引擎，自动检测并复用既有订阅
- 免装第三方 App 的 iOS 16.4+ 锁屏推送（Web Push/VAPID，含 Bark 回退）
- 零 token shell 巡检与 rs-patrol 线程绑定 AI 定时巡检
- 4 套内置 Agent Skills 可让 AI Agent 代为部署与配置

## 适用场景

- 在手机上监控和调度笔记本/实验室工作站上运行的 AI 实验任务
- 实验室多人共享一台主机并保持工作区与助理数据隔离
- 用自然语言维护会议截止日期提醒与每日简报

## 场景标签

`AI 助手` `科研工具` · 领域:对话与助手

## 证据(README 行号)

> L3: **A self-hosted, mobile-first AI Research & Coding Workbench for Antigravity (`agy`), OpenAI Codex (`codex`), and Cl
> L11: Most CLI agents (`agy`, `codex`, `claude`) are amazing in a desktop terminal, yet painful to monitor or steer from 
> L13: - **Unified 3-Engine Workbench (`agy` · `codex` · `claude`)**: Auto-detects installed CLIs (works even if you only 

## 星数曲线

```mermaid
xychart-beta
    title "jinghan-yu/personalAIstudio 星数(近 4 点)"
    x-axis ["2026-12-07", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-07 3 → 2026-12-31 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `767ab9d4e8c0` · [字段定义](../../DATASET.md)*
