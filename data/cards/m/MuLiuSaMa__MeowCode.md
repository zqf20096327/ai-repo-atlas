# MuLiuSaMa/MeowCode

⭐ 63 · TypeScript · GPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/MuLiuSaMa/MeowCode) · [官网](https://meowcode.cn) · 个人维护 · 中文 README

**架构可自由编辑的本地编程 Agent 桌面应用**

基于 Electron + React 的本地编程 Agent 桌面应用，内核以本地 HTTP/SSE 服务运行、与界面仅通过事件流通信，可脱离 Electron 单独运行。提供文件读写、命令执行、浏览器操作、电脑控制等工具与四档审批机制，内置 13 种 Agent 角色的分层编排（架构以 JSON 配置编辑、保存即生效），并包含 Token 压缩治理、插件/MCP/技能市场、多来源数据导入与实验性自我学习。需 Windows 10/11 x64、Node.js 20+ 与 pnpm，密钥仅驻留内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内核与界面解耦，agent server 可被任意 HTTP 客户端接入
- 13 种角色、T0/T1/T2 分层编排，架构存于可编辑的 harness.json
- Token 治理：原生压缩、本地摘要、工具输出三层治理与输出预算预检
- 内置市场 186 条技能/插件/MCP，支持从 Qoder、Codex 等应用导入数据

## 适用场景

- 在桌面端用自然语言驱动 Agent 完成代码修复与实现
- 按项目自定义多 Agent 编排与审批门禁
- 长会话场景下控制 Token 消耗与缓存命中
- 把其他 Agent 工具的技能、记忆与 MCP 配置迁移过来

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L18: 一个**架构可以随你改**的本地编程 Agent 桌面应用。
> L36: - 支持 Anthropic Messages、OpenAI Chat Completions、OpenAI Responses 三种协议。
> L55: - 13 种内置角色：`general` / `explore` / `planner` / `scoper` / `depth-prober` / `implementer` / `reviewer` / `verifier` 

## 星数曲线

```mermaid
xychart-beta
    title "MuLiuSaMa/MeowCode 星数(近 17 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 10 --> 64
    line [14, 21, 25, 26, 29, 30, 32, 34, 36, 38, 39, 40, 41, 43, 53, 60, 60]
```

2026-11-08 14 → 2026-12-08 60（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `6694eabc6ed4` · [字段定义](../../DATASET.md)*
