# seeyaSisyphus/cyberslots

⭐ 110 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/seeyaSisyphus/cyberslots) · 个人维护 · 中文 README

**把 8 款 AI 编程 Agent CLI 装进同一桌面与手机工作台**

基于 Electron 的多引擎 AI 编程 Agent 桌面客户端，统一接入本机的 Claude Code、Codex、Kimi Code、opencode、Oh My Pi、Pi、DeepSeek Harness、Antigravity 八款 CLI，复用本机登录态并支持会话中途换引擎。核心机制包括：内置 MCP 实现跨引擎子代理调度、2~3 引擎同题赛马（盲跑规划、交叉反驳、裁判融合、独立审计）、影子 Git 快照与 Worktree 隔离回退，以及手机 PWA 扫码远控（插话、审批、看 Diff）。运行需 Node.js ≥22.19 并至少装一款上述 CLI。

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

- 8 款本机 CLI 引擎直连，零中转代理，支持对话中途无感换引擎
- 内置 MCP 跨引擎子代理调度（XAgent）与协作看板
- 多模型赛马流程：盲跑规划→交叉反驳→裁判融合→独立审计
- 手机 PWA 远控与影子 Git 提问级一键回退

## 适用场景

- 在同一个界面里切换使用多款 AI 编程 CLI
- 让多个引擎对同一任务出方案并交叉比较
- 用手机远程监控和干预电脑上运行的编码任务

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3:  把主流 AI 编程 Agent 装进同一个桌面与手机工作台——多模型赛马、跨引擎子代理、手机全功能远控，一屏掌控。
> L19: - **8 大引擎直连本机 CLI** — 支持 **Claude Code、Codex、Kimi Code、opencode、Oh My Pi (omp)、Pi、DeepSeek Harness (DSH)、Antigravit

## 星数曲线

```mermaid
xychart-beta
    title "seeyaSisyphus/cyberslots 星数(近 7 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 0 --> 120
    line [4, 5, 6, 8, 48, 85, 110]
```

2026-12-13 4 → 2026-12-22 110（+106）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `fa5560e0ace4` · [字段定义](../../DATASET.md)*
