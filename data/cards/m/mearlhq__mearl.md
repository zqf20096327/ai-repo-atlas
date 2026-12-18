# mearlhq/mearl

⭐ 90 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/mearlhq/mearl) · [官网](https://mearlhq.github.io/mearl/) · 组织维护 · 中文 README

**让 AI Agent 跨网页/桌面/手机执行实景验证的接入工具**

Mearl 让 AI Agent 复用日常已登录的 Chrome 进行实景操作与验证：基于交互快照读取页面、点击填表、上传下载、截屏，查看网络请求与控制台日志，实时 Mock 接口验证空态/异常分支，并可复用 Cookie 免开标签页直发 HTTP 请求。通过 CLI、Skill、`mearl run` 脚本、TypeScript SDK 与可选 MCP Server 接入 Agent；按需安装官方 Provider 可延伸到 macOS/Windows/Linux 原生 App 与 iOS/Android 真机、模拟器。需 Node.js 20.18+，源码构建需 Node 22.23.4+ 与 pnpm。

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

- 复用已登录 Chrome 的标签页与登录态，Agent 直接操作页面
- 网络诊断与实时响应 Mock，验证空态和异常分支
- 同一套命令经 Provider 延伸到桌面原生 App 与手机真机/模拟器
- CLI / Skill / TS SDK / 可选 MCP 多种 Agent 接入方式

## 适用场景

- 让 Claude Code / Cursor 等 Agent 实际操作网页完成验证
- 调试页面网络请求并 Mock 响应测试异常分支
- 同一工作流覆盖已登录 Chrome、桌面 App 与手机真机
- 把重复检查流程沉淀为可复用的 Skill

## 场景标签

`浏览器自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L19: 从你日常已登录的 Chrome 起步——运行 `npx @mearl/setup` 即可通过 CLI、Skill 或可选 MCP 接入，无需额外下载浏览器。Agent 可直接复用现有标签页与登录态，操作页面、查看网络请求与控制台日
> L30: - **低上下文接入与流程复用**。默认支持 CLI、Skill 与 `mearl run` 批量脚本，也提供 TypeScript SDK 与可选 MCP Server；重复任务可封装为带命令或工具箱界面的 Skill。
> L155: |`packages/agent-runtime` · `packages/daemon-core`|模型、任务和进程运行时|

## 星数曲线

```mermaid
xychart-beta
    title "mearlhq/mearl 星数(近 7 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 9 --> 97
    line [16, 27, 37, 50, 60, 70, 90]
```

2026-12-12 16 → 2026-12-18 90（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `c8c7be4a2c72` · [字段定义](../../DATASET.md)*
