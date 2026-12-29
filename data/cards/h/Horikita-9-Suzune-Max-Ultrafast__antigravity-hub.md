# Horikita-9-Suzune-Max-Ultrafast/antigravity-hub

⭐ 14 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Horikita-9-Suzune-Max-Ultrafast/antigravity-hub) · [官网](https://antigravity-hub-site.amplify.app) · 个人维护 · 中文 README

**为 Google Antigravity 提供上下文监控、代码审查与生态治理的 MCP 控制中心**

以 MCP App 与统一 hub-daemon 监控核心运行的 Antigravity 配套控制中心，含 3 个默认开启的安全核心模块：上下文 6 维透视与跨会话累计用量统计（本地 SQLite、双币种费用估算、TTFT/TPS 指标）、基于 Git Diff 的本地代码审查（8 条静态规则与隔离 Subagent 深度审查）、插件/MCP 生态治理与场景预设。另有默认关闭且隐藏的客户端增强（本地壁纸注入 app.asar，README 明示存在签名破坏与风控风险，提供一键还原）。要求 Node.js >= 24，零第三方运行时依赖，提供 Release 插件包免安装使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 上下文 6 维构成透视、跨会话累计用量统计与费用估算看板
- 零依赖 Git Diff 本地代码审查（8 条 L1 静态规则 + L2 隔离 Subagent 审查）
- 插件/MCP 生态治理：4 支柱健康评分、场景预设与快照回滚
- 统一 hub-daemon 核心，支持 Win32 原生 120fps 悬浮球与可选跨会话自动接力

## 适用场景

- 监控 Antigravity 会话上下文占用与累计 Token 消耗
- 提交前对新增代码做本地安全与质量预检
- 管理过多插件与 MCP 服务并按场景一键切换预设
- 官方升级后核验客户端补丁状态并一键还原原版

## 场景标签

`代码审查` `LLM 可观测性` · 领域:编码与开发

## 证据(README 行号)

> L7: **专为 Google Antigravity 打造的模块化原生控制中心（MCP App & 统一 `hub-daemon` 监控核心）：3 大纯安全核心模块（上下文监控与记忆库 / 本地代码审查 / 生态治理）+ 可插拔模块管理 
> L16: > **核心承诺**：实时监控与面板交互 **0 模型 Token 消耗** ｜ **绝不向业务代码仓库写入任何缓存文件** ｜ **零第三方运行时依赖（无 `node_modules`）** ｜ **直面 Antigravity
> L31: **Antigravity Hub v2.1.1** 采用统一的 `hub-daemon` 监控核心与 `Module Registry` 可插拔模块架构——默认仅展示零篡改安全核心模块（宽屏 `56px` 左侧图标栏 / 窄屏顶

## 星数曲线

```mermaid
xychart-beta
    title "Horikita-9-Suzune-Max-Ultrafast/antigravity-hub 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-29"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-11-30 13 → 2026-12-29 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `4671207f49cc` · [字段定义](../../DATASET.md)*
