# MuLiuSaMa/MeowCode

⭐ 82 · Rust · GPL-3.0 · 推送 2026-12-13 · [GitHub](https://github.com/MuLiuSaMa/MeowCode) · [官网](https://meowcode.cn) · 个人维护 · 中文 README

**可自由编辑架构的本地编程 Agent 桌面应用**

基于 Electron + React 的桌面编程 Agent，内核为独立 Rust 服务端（meow-agent-server），UI 仅通过 HTTP/SSE 通信，内核可单独运行或替换。支持 Anthropic/OpenAI 三种协议接入多家服务商，提供文件编辑、命令执行、浏览器操作、子 Agent 与 T0/T1/T2 分层编排；角色、门禁、工具白名单写在可编辑的架构图配置中，保存即生效。Token 治理、审批四档、会话持久化与自我学习（实验性，默认关闭）为内置能力。需要 Windows 10/11、Node.js 20+ 与 Rust 1.85+，从源码构建或打包安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内核与界面解耦：Rust 服务端可独立运行，任何 HTTP 客户端可接入
- 架构图配置化编排：13 种角色、三层 lane、门禁条件保存即生效
- Token 三层治理：原生压缩、本地摘要、输出预算预检
- 内置市场 186 条技能/插件/MCP，支持从多款同类工具导入数据

## 适用场景

- 让 Agent 在本地工作区完成代码修复、重构与验证
- 通过编辑 harness.json 自定义多 Agent 编排流程
- 长会话下控制 Token 消耗与缓存命中
- 将其他 Agent 工具的技能与会话迁移到本工具

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L37: 一个**架构可以随你改**的本地编程 Agent 桌面应用。
> L55: - 支持 Anthropic Messages、OpenAI Chat Completions、OpenAI Responses 三种协议。
> L169: 需要 Windows 10/11 x64、Node.js 20+、pnpm 与 Rust 1.85+（edition 2024）。

## 星数曲线

```mermaid
xychart-beta
    title "MuLiuSaMa/MeowCode 星数(近 17 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 28 --> 85
    line [32, 34, 36, 38, 39, 40, 41, 43, 53, 60, 63, 69, 71, 75, 76, 77, 81]
```

2026-11-18 32 → 2026-12-17 81（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `becda7b3c9ad` · [字段定义](../../DATASET.md)*
