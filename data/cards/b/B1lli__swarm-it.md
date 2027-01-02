# B1lli/swarm-it

⭐ 3 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/B1lli/swarm-it) · [官网](https://swarm-it-showcase.pages.dev) · 个人维护 · 中文 README

**给多编码 Agent 调度并行的纯标准库 Python 排程器**

纯 Python 3.9+ 标准库实现（零依赖、MIT），用于并行编排 Claude Code、Codex CLI、Gemini CLI/Antigravity 及自定义 API 池。核心机制包括：额度到期前的高 ROI 任务收割（EV/WSJF 排序）、429 退避与 30m/50m 提示缓存节奏控制、CPU/RAM/磁盘资源底线保护、写范围冲突锁与 DAG 环检测。提供 12 个 CLI 子命令（capacity/doctor/quickstart/plan/report 等），附带可离线复现的 0-token A/B 评估模拟器。平台方面 macOS 已验证、Linux 走 CI、Windows/WSL 为 beta。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两种调度目标：speed 模式最小化工期，quota 模式在额度重置前最大化已验证 ROI
- 429 退避采用 0.8x 系数，30m/50m 定时器保活提示缓存避免整小时全量重建
- 6 道并行门控：目标红线、写范围锁、DAG 环检测、P90 队列上限、主机余量等
- 纯标准库零依赖，提供 22 场景 0-token 可复现评估与自消融实验数据

## 适用场景

- 周/5 小时额度即将重置时，让多个编码 Agent 并行消化剩余额度
- 多个 Agent 同时改同一仓库时避免文件写冲突与 429 风暴
- 在有限 CPU/内存/磁盘的主机上安全控制并行任务数

## 场景标签

`多智能体` `编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L36: `swarm-it` orchestrates **Claude Code**, **Codex CLI**, **Gemini CLI / Antigravity**, and any custom API pool in pa
> L123: - **Mode A (`speed`, Deadline / Endless Quota)**: *“I have plenty of quota and zero time.”* Minimize wall-clock **
> L159: ## CLI Cheat Sheet (12 Subcommands, Pure Stdlib)

## 星数曲线

```mermaid
xychart-beta
    title "B1lli/swarm-it 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `5e0fdea8c333` · [字段定义](../../DATASET.md)*
