# mearlhq/mearl

⭐ 168 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/mearlhq/mearl) · [官网](https://mearlhq.github.io/mearl/) · 组织维护 · 中文 README

**让 AI Agent 验证网页/桌面/手机的本地操作工具**

Mearl 通过 CLI/Skill/MCP 三种接入方式，复用用户已登录的 Chrome/Edge 浏览器，让 AI Agent 进行网页操作、网络抓包与实时 Mock，并可通过可选 Provider 扩展到桌面原生 App 与手机真机。默认本机 IPC + Native Messaging 通信，数据不经第三方中转，支持随时人工接管。支持 Claude Code、Codex 等 Agent 接入，提供 TS SDK 与可沉淀重复流程的 Skill 机制，附带用户脚本管理、设计稿对比等工具箱扩展。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 复用已登录浏览器，无需另下浏览器
- 免开页带 Cookie 直调 HTTP 接口并实时 Mock 响应
- 可选 Provider 扩展桌面原生 App 与 Android/iOS 真机
- 沉淀抓包与重复流程为可复用 Skill（CLI/TS SDK/MCP）

## 适用场景

- 让 Agent 自动操作网页完成表单提交与截图验证
- 临时 Mock 接口响应验证空态与异常分支 UI
- 在手机真机上让 Agent 操作应用并截屏检查
- 将重复操作流程封装为 Skill 供后续复用

## 场景标签

`浏览器自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L22: 直接复用你日常已登录的 Chrome / Edge，无需另下浏览器；一套 CLI / Skill / MCP 即可覆盖网页操作、网络抓包与实时 Mock，并按需扩展到桌面原生 App 与手机真机。
> L24: 支持 **Claude Code、Codex、Antigravity、WorkBuddy** 等任意 Agent；默认全本地通信（本机 IPC + Native Messaging），数据不经第三方中转，随时可暂停由人工接管。
> L41: Claude Code / Codex / Antigravity 等（需 Node.js ≥ 20.18.0）：

## 星数曲线

```mermaid
xychart-beta
    title "mearlhq/mearl 星数(近 19 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1 --> 182
    line [16, 27, 37, 50, 60, 70, 90, 119, 135, 145, 155, 156, 158, 157, 158, 163, 166, 167, 167]
```

2026-12-12 16 → 2027-01-02 167（+151）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `241e56c1a2e1` · [字段定义](../../DATASET.md)*
