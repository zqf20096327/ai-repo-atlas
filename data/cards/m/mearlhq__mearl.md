# mearlhq/mearl

⭐ 167 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/mearlhq/mearl) · [官网](https://mearlhq.github.io/mearl/) · 组织维护 · 中文 README

**让 AI Agent 操作并验证网页、桌面与手机的工具**

Mearl 提供 CLI、Skill 与 MCP 三种接入方式，复用用户已登录的 Chrome/Edge，让 AI Agent 执行网页操作、网络抓包、接口实时 Mock、带 Cookie 发请求等任务；桌面原生 App 与 Android/iOS 真机通过可选 Provider 扩展连接。默认走本机 IPC 与 Native Messaging 通信，支持人工接管暂停；通过 `mearl run` 脚本与 TS SDK 复用流程，仓库另附多个工具箱（AI 油猴、设计稿对比等）。源码构建要求 Node.js ≥ 22.23.4 与 pnpm 10.34.5。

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

- CLI / Skill / MCP 一套接口覆盖网页操作、抓包与实时 Mock
- 复用已登录浏览器 Cookie 免标签页发 HTTP 请求
- 通过 Desktop/Mobile Provider 连接桌面原生 App 与 Android/iOS 真机
- 检查点只抓本次新增请求，可原地 Mock 响应验证异常分支

## 适用场景

- 让 Agent 在已登录的浏览器里代为点表单、截图、抓报错请求
- Mock 接口响应以验证页面空态与异常分支
- 在手机真机上让 Agent 打开页面并截图

## 场景标签

`浏览器自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L22: 直接复用你日常已登录的 Chrome / Edge，无需另下浏览器；一套 CLI / Skill / MCP 即可覆盖网页操作、网络抓包与实时 Mock，并按需扩展到桌面原生 App 与手机真机。
> L24: 支持 **Claude Code、Codex、Antigravity、WorkBuddy** 等任意 Agent；默认全本地通信（本机 IPC + Native Messaging），数据不经第三方中转，随时可暂停由人工接管。
> L35: - **低上下文复用流程**：默认使用 CLI、Skill 与 `mearl run` 批量脚本（亦提供 TS SDK 与可选 MCP），可将重复流程沉淀为带工具箱界面的 Skill。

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `c8482d2ba5bc` · [字段定义](../../DATASET.md)*
