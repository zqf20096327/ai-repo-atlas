# mearlhq/mearl

⭐ 70 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/mearlhq/mearl) · [官网](https://mearlhq.github.io/mearl/) · 组织维护 · 中文 README

**让 AI Agent 统一操作浏览器、桌面 App 与手机的接入层**

提供 CLI、Skill、`mearl run` 脚本、TypeScript SDK 与可选 MCP Server 等接入方式，让 Agent 基于交互快照与元素引用读取页面、点击、填表、上传下载，并查看网络请求与控制台日志、实时 Mock 响应；可复用日常 Chrome 的标签页与登录态，免标签页发送带 Cookie 的 HTTP 请求；按需安装官方 Provider 后还可控制 macOS/Windows/Linux 原生 App 与 Android/iOS 真机、模拟器及 WebView。运行需 Node.js ≥20.18.0，复用 Chrome 扩展需 Chrome 120+。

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

- 复用日常 Chrome 登录态与标签页，支持免标签页带 Cookie 直发 HTTP 请求
- 网络诊断与实时响应 Mock，用于调试空状态与异常分支
- 官方 Provider 扩展至 macOS/Windows/Linux 原生控件树与手机真机/模拟器
- CLI、Skill、TS SDK 与可选 MCP Server 多种 Agent 接入方式

## 适用场景

- 让编码 Agent（如 Claude Code）直接操作我已登录的 Chrome 完成网页任务
- 调试网页时让 Agent 查看请求响应并用 Mock 验证异常分支
- 用同一套命令同时自动化桌面 App 和手机真机/模拟器
- 把重复的浏览器操作封装成 Skill 批量运行

## 场景标签

`浏览器自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L19: 让 Agent 在浏览器里操作页面、查看网络请求和控制台日志，并验证结果。可接入日常使用的 Chrome，沿用已有标签页和登录态；安装官方 Provider 后，还能用同一套命令控制桌面原生 App 与手机。
> L28: - **低上下文接入与流程复用**。默认支持 CLI、Skill 与 `mearl run` 批量脚本，也提供 TypeScript SDK 与可选 MCP Server；重复任务可封装为带命令或工具箱界面的 Skill。

## 星数曲线

```mermaid
xychart-beta
    title "mearlhq/mearl 星数(近 6 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 11 --> 75
    line [16, 27, 37, 50, 60, 70]
```

2026-12-12 16 → 2026-12-17 70（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `07b2f150e59a` · [字段定义](../../DATASET.md)*
