# mearlhq/mearl

⭐ 145 · TypeScript · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/mearlhq/mearl) · [官网](https://mearlhq.github.io/mearl/) · 组织维护 · 中文 README

**让 AI Agent 操作网页/桌面/手机做实景验证的 CLI/Skill/MCP 工具**

Mearl 以 CLI、Skill 与 MCP 三种接入方式，让 Agent 复用用户已登录的 Chrome/Edge 完成网页操作、网络抓包与实时响应 Mock；通过可选 Provider 扩展到桌面原生应用与 Android/iOS 真机。默认走本机 IPC 与 Native Messaging 通信，支持人工接管。面向使用 Claude Code、Codex 等 Agent 的开发者，用于自动化验证 Web 与客户端功能；源码构建要求 Node.js ≥ 22.23.4 与 pnpm。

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

- 复用已登录浏览器登录态，免另下浏览器；支持静默后台交互与人工接管
- 检查点抓包与实时接口 Mock，可带 Cookie 免标签页发请求
- 可选 Provider 连接桌面原生 App 与 Android/iOS 真机（免 APK、Android 零 adb 无线）
- 提供 TS SDK 与 `mearl run` 脚本，可将流程封装为 Skill 复用

## 适用场景

- 让 Agent 按步骤操作网页并只抓本次新增的报错请求
- 临时 Mock 接口响应，截取空态与异常分支页面验证
- 在连接的真机或模拟器上让 Agent 完成移动端操作与截图

## 场景标签

`浏览器自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L22: 直接复用你日常已登录的 Chrome / Edge，无需另下浏览器；一套 CLI / Skill / MCP 即可覆盖网页操作、网络抓包与实时 Mock，并按需扩展到桌面原生 App 与手机真机。
> L24: 支持 **Claude Code、Codex、Antigravity、WorkBuddy** 等任意 Agent；默认全本地通信（本机 IPC + Native Messaging），数据不经第三方中转，随时可暂停由人工接管。
> L35: - **低上下文复用流程**：默认使用 CLI、Skill 与 `mearl run` 批量脚本（亦提供 TS SDK 与可选 MCP），可将重复流程沉淀为带工具箱界面的 Skill。

## 星数曲线

```mermaid
xychart-beta
    title "mearlhq/mearl 星数(近 10 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 4 --> 157
    line [16, 27, 37, 50, 60, 70, 90, 119, 135, 145]
```

2026-12-12 16 → 2026-12-21 145（+129）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `a34bfd86b228` · [字段定义](../../DATASET.md)*
