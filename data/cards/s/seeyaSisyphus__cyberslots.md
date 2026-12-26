# seeyaSisyphus/cyberslots

⭐ 164 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/seeyaSisyphus/cyberslots) · 个人维护

**把 8 个本地 AI 编码 CLI 整合为一个桌面工作台的编排客户端**

基于 Electron 的桌面及移动端 PWA 客户端，将用户本地已安装的 8 个 AI 编码代理 CLI（Claude Code、Codex、Kimi Code、opencode、Oh My Pi、Pi、DeepSeek Harness、Antigravity）编排为一个工程团队：提供多模型盲评竞速（盲规划→交叉驳斥→裁决综合→构建→独立审计）、跨引擎子代理委派（内置 MCP，工作树隔离）、会话中途无上下文损失切换引擎、Shadow Git 逐轮快照回滚、内置开发浏览器与 Computer Use。前提是本地需装有至少一个受支持的 CLI，复用其认证与配置。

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

- 直接调用 8 个本地 CLI，复用现有配置与认证，中途切换引擎自动交接上下文
- 多模型竞速：2–3 个模型盲规划、交叉驳斥、裁决综合、独立审计与分阶段成本统计
- 内置 MCP 将任意引擎作为子代理派发，配合 Git Worktree 隔离并行改动
- 移动端 PWA 扫码远程运行桌面工作台（LAN 直连或自托管 relay）

## 适用场景

- 让多个 AI 编码代理互相审查方案，减少单一代理的返工
- 并行派发子任务给不同引擎的子代理并合并结果
- 在手机上远程查看/控制桌面上的代理会话与工具审批

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L21: **CyberSlots orchestrates the 8 local AI Agents you already use into one engineering team.** Make rivals challenge 
> L33: - **8 Engines, Direct Local CLI** — Supports **Claude Code, Codex, Kimi Code, opencode, Oh My Pi (omp), Pi, DeepSee

## 星数曲线

```mermaid
xychart-beta
    title "seeyaSisyphus/cyberslots 星数(近 11 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 180
    line [4, 5, 6, 8, 48, 85, 110, 122, 129, 156, 164]
```

2026-12-13 4 → 2026-12-26 164（+160）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `ad41c2314d92` · [字段定义](../../DATASET.md)*
