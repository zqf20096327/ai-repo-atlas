# teydra/OpenAutark

⭐ 44 · TypeScript · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/teydra/OpenAutark) · [官网](https://openautark.com) · 个人维护

**在个人电脑上运行 AI 团队的开源桌面应用：管理者分派任务给专家 agent**

Electron 桌面应用，本地运行一个由管理者与专家 agent 组成的团队：用户给管理者一个目标，其规划、分派任务并回报。agent 通过已有的 Claude Code/Codex 订阅、API key 或本地模型服务运行。安全上分 Trust AI 与 Secure 两种模式，后者在运行时层关闭文件、shell、web、花钱等能力。提供 Windows/macOS/Linux 安装包与 Android 客户端（iOS 经 PC 提供的 web app 接入），含设备互联的 meeting server 可自托管。源码以 Apache-2.0 发布。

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

- 管理者规划并委派任务给专家 agent，含技能共享库
- Secure mode 在运行时层（非提示词）关闭文件/shell/web/支付等能力
- 支持 Claude Code、Codex 计划、API key 与本地模型服务接入
- 提供 Windows/macOS/Linux 安装包与 Android 客户端及自托管 meeting server

## 适用场景

- 在本地 PC 上运行多 agent 团队完成目标
- 复用已有的 Claude Code/Codex 订阅或本地模型跑 agent
- 需要按能力开关控制 agent 权限的场景
- 跨设备（手机/多台 PC）接入同一 agent 团队

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Open-source desktop app that runs a team of AI agents on your own PC: a manager agent hires specialists, hands out
> L15: work through the AI plans you already have (Claude Code, Codex and others), API keys or local model servers. Everyt
> L178: Autark adds no sandbox of its own (in Secure mode, Codex runs in its write sandbox). Secure mode closes capabiliti

## 星数曲线

```mermaid
xychart-beta
    title "teydra/OpenAutark 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 41 --> 45
    line [42, 43, 44, 44]
```

2026-11-30 42 → 2026-12-04 44（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `a619f52a81cc` · [字段定义](../../DATASET.md)*
