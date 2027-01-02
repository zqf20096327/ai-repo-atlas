# InferiorDuck/Move

⭐ 10 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/InferiorDuck/Move) · 组织维护 · 中文 README

**给多账号运营者的 AI 操控指纹浏览器**

基于 Chromium 的指纹浏览器，提供独立进程与数据目录的环境隔离、按环境配置 HTTP/SOCKS5 代理与断线拦截、出口 IP/DNS/WebRTC/时区体检等功能。AI 相关机制为任务空间：AI 在后台空间操作页面，支持页面结构快照、拟人鼠标轨迹、人工接管 handOff()，并通过 move-sdk（TypeScript）并发调度多环境。提供 Windows x64 安装包与面向 AI Coding Agent 的 skill 安装命令，README 附带 7 个防检测站的实测截图。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每环境独立进程、缓存与账号数据，支持 HTTP/SOCKS5 代理与断线自动拦截
- AI 任务空间后台运行，提供页面快照、拟人鼠标轨迹与打字节奏
- handOff() 人机接管与 move-sdk runMatrix 多环境并发调度
- 提供一键安装的 Agent Skill，自动适配 Claude/Cursor/Codex/Antigravity

## 适用场景

- 多账号环境下隔离指纹与代理，批量管理浏览器环境
- 让 AI Agent 在隔离空间中执行网页自动化任务
- 扫码或验证码环节手动接管后自动交回 AI

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L29: - **独立进程与数据目录**：每个环境独立进程、独立缓存与账号数据，互不串号；系统环境与指纹特征全链路自洽。
> L36: - **环境 → 空间双层工作台**：AI 在专属任务空间后台干活，不抢你的鼠标和标签页；内置页面结构快照、拟人鼠标轨迹与自然打字节奏。
> L81: **2. 一键安装 Agent Skill**（自动适配 Claude / Cursor / Codex / Antigravity）：

## 星数曲线

```mermaid
xychart-beta
    title "InferiorDuck/Move 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-30 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `4f6f69b92ec3` · [字段定义](../../DATASET.md)*
