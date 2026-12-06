# leopu00/job-hunter-team

⭐ 55 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/leopu00/job-hunter-team) · [官网](https://jobhunterteam.ai) · 个人维护

**自托管的 AI agent 求职团队：从职位发现到定制 CV 全流程**

由多个分工 agent 组成的自托管求职自动化系统：Scout 找职位、Analyst 验证、Scorer 按用户画像 0–100 打分排序、Writer 生成定制简历与求职信、Critic 盲审三轮，Captain 编排并可按预算独立节流/扩缩各角色。每个 agent 是支持 CLI 上的自主会话，共享 SQLite 保持状态。运行在 Podman 容器内，依赖专用 LLM 订阅而非 API key；本地模型目前仅能替 Scorer，0.4 版仅支持 Apple silicon Mac，Linux 实验性，不支持 Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 类工作 agent + Captain/Sentinel/Assistant/Mentor 常驻核心的多角色编排
- 容器内自托管，凭 provider 订阅运行，无需 API key 的订阅路径
- 共享 SQLite 状态同步与事件驱动的每周预算看护
- Tauri 2 桌面端 + CLI（可由 Claude Code/Codex 等驱动）+ 云面板 + Telegram 四种界面

## 适用场景

- 让 agent 团队全天候扫描职位板并筛选强匹配职位
- 批量生成针对各职位的定制简历与求职信并经盲审质检
- 在固定订阅预算内管理长周期无人值守求职运行

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Your AI agent team that hunts jobs for you.
> L23: Job hunting is a second job on top of your job: scanning boards daily, qualifying listings, tailoring every applica
> L25: Everything runs **in your container** — on your Mac (Apple silicon) or on your VPS, with your profile, your data an

## 星数曲线

```mermaid
xychart-beta
    title "leopu00/job-hunter-team 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-12-02", "2026-12-05", "2026-12-06"]
    y-axis "stars" 51 --> 56
    line [52, 53, 54, 55, 55]
```

2026-11-06 52 → 2026-12-06 55（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `0caa3d2ad4c8` · [字段定义](../../DATASET.md)*
