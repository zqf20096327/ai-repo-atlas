# niki914/zafiro

⭐ 455 · Kotlin · MIT · 推送 2026-12-31 · [GitHub](https://github.com/niki914/zafiro) · 个人维护 · 中文 README

**开源跨平台 BYOK 手机 AI Agent（Android/iOS）**

基于 Kotlin Multiplatform 共享核心的开源 Agent 应用，用户自带 API key（BYOK），通过 Phone-Use（无障碍树/截图自动化）跨应用执行任务，支持 Skills、MCP 双向（客户端与服务端）、本地记忆与工作区；可原生运行 Python 3 与 Shell、SSH 连接远程机器，并可在设备上编写并即时生效的 Xposed hooks（需 Root）。敏感数据请求前本地脱敏，Shell 命令逐条审批。Android 提供 APK，iOS 提供 IPA，也可从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Phone-Use 跨应用自动化：无障碍树+截图，Shizuku 后台虚拟屏运行
- 双向 MCP：连接外部 MCP 服务，或将手机暴露为 MCP server 供编码 agent 调用
- CodeMode：QuickJS 沙箱 + BM25 渐进式工具发现以降低 token 消耗
- 本地敏感数据脱敏与 Shell 四模式审批策略

## 适用场景

- 用自己的 API key 在手机上运行能跨应用执行任务的 Agent
- 把手机作为 MCP 工具暴露给外部编码 agent
- Root 设备上接管 Breeno/小爱等系统语音助手
- 设备端编写并应用 Xposed hooks 定制应用行为

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L25: Zafiro is an open-source cross-platform BYOK Agent powered by a shared Kotlin Multiplatform core, supporting Androi
> L27: Zafiro is more than just a chatbot—it can perform tasks across apps through Phone-Use, with full support for Skills

## 星数曲线

```mermaid
xychart-beta
    title "niki914/zafiro 星数(近 24 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 405 --> 460
    line [409, 413, 414, 415, 418, 421, 422, 425, 428, 429, 433, 436, 435, 437, 439, 441, 443, 446, 449, 453, 455, 456, 455, 455]
```

2026-12-04 409 → 2027-01-02 455（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `4a090592d364` · [字段定义](../../DATASET.md)*
