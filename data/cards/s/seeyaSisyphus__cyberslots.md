# seeyaSisyphus/cyberslots

⭐ 184 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/seeyaSisyphus/cyberslots) · 个人维护 · 中文 README

**8 个本地编码 Agent 的桌面/移动统一编排客户端**

基于 Electron 的桌面客户端，将用户本机已装的 8 个编码 Agent CLI（Claude Code、Codex、Kimi Code、opencode、Oh My Pi、Pi、DeepSeek Harness、Antigravity）编排为一个工作台：会话中切换引擎并保留上下文、通过内置 MCP 跨引擎派发子代理、2–3 模型盲写规划-交叉反驳-评审合成-独立审计的 Race 流程，并附带 Shadow Git 回滚、Worktree 隔离、内置浏览器与手机 PWA 远程控制。不内置代理服务，复用本地 CLI 的配置与鉴权，需至少装一个受支持的 CLI 才能工作。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 8 个本地编码 CLI，零代理、复用本地配置与登录
- 跨引擎子代理（XAgent）：任意引擎经内置 MCP 派发其他引擎，任务卡与 Worktree 隔离
- Multi-Model Race：盲写规划→交叉反驳→评审合成→构建→盲审计，含分阶段成本统计
- 手机 PWA 扫码远程控制桌面：中途转向、工具审批、diff 审阅、Worktree 合并

## 适用场景

- 同时使用多个编码 CLI，想在同一界面切换与并行派活
- 让 2–3 个模型对同一任务独立出方案并互相挑错后合并
- 出门在外用手机查看和干预家里电脑上跑的编码任务
- 给编码 Agent 的改动做独立审计与一键回滚

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L28: **CyberSlots orchestrates the 8 local AI Agents you already use into one engineering team.** Make rivals challenge 
> L40: Grab a prebuilt installer from **GitHub Releases (latest)** — no Node.js required. Just make sure you have at least
> L61: - **8 Engines, Direct Local CLI** — Supports **Claude Code, Codex, Kimi Code, opencode, Oh My Pi (omp), Pi, DeepSee

## 星数曲线

```mermaid
xychart-beta
    title "seeyaSisyphus/cyberslots 星数(近 16 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 193
    line [4, 5, 6, 8, 48, 85, 110, 122, 129, 156, 164, 166, 172, 173, 176, 176]
```

2026-12-13 4 → 2027-01-02 176（+172）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `0ca46f69797a` · [字段定义](../../DATASET.md)*
