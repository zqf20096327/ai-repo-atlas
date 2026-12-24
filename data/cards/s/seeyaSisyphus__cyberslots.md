# seeyaSisyphus/cyberslots

⭐ 129 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/seeyaSisyphus/cyberslots) · 个人维护 · 中文 README

**统一运行 8 种 AI 编码 CLI 的桌面/移动工作台**

基于 Electron 的桌面客户端（配移动 PWA），将本地已装的 8 个 AI 编码 CLI（Claude Code、Codex、Kimi Code、opencode、Oh My Pi、Pi、DSH、Antigravity）接入统一工作台：复用本地 CLI 配置与认证、聊天中切换引擎并自动交接上下文、跨引擎派发子代理、多模型竞速流程、Shadow Git 回滚与 Worktree 隔离。前置要求 Node.js >= 22.19 且本地装有至少一个支持的 CLI，启动时自动检测。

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

- 接入 8 个本地 CLI，复用其配置与认证，无代理层
- 跨引擎子代理（XAgent）：任一引擎可经 MCP 派发其他引擎
- 多模型竞速：盲规划→交叉反驳→裁决→构建→独立审计与成本分账
- 移动 PWA 远程控制桌面会话（LAN 直连或自托管 relay）

## 适用场景

- 在同一个界面里使用多个 AI 编码 CLI 并随时切换引擎
- 让不同引擎的模型并行出方案并互相评审、由裁判合成
- 用手机远程查看/控制电脑上运行的编码会话与代码差异

## 场景标签

 · 领域:开发者工具/AI 编码客户端

## 证据(README 行号)

> L3:  One desktop &amp; mobile workbench for all your AI coding agents — race models, dispatch cross-engine subagents, an
> L19: - **8 Engines, Direct Local CLI** — Supports **Claude Code, Codex, Kimi Code, opencode, Oh My Pi (omp), Pi, DeepSee

## 星数曲线

```mermaid
xychart-beta
    title "seeyaSisyphus/cyberslots 星数(近 9 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 0 --> 141
    line [4, 5, 6, 8, 48, 85, 110, 122, 129]
```

2026-12-13 4 → 2026-12-24 129（+125）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `44dd96014247` · [字段定义](../../DATASET.md)*
