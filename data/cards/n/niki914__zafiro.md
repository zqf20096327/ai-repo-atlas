# niki914/zafiro

⭐ 457 · Kotlin · MIT · 推送 2027-01-01 · [GitHub](https://github.com/niki914/zafiro) · 个人维护 · 中文 README

**跨平台 BYOK 手机 Agent：跨应用执行任务并支持 MCP**

Zafiro 是基于 Kotlin Multiplatform 共享核心的开源 BYOK Agent 应用，支持 Android 与 iOS。除对话外，可通过 Phone-Use（无障碍树与截图自动化）跨应用执行任务，内置 Skills、MCP 客户端/服务器、本地记忆，支持设备端 Python 3、Shell、Termux 与 SSH，可即时编写并生效 Xposed Hook。敏感数据请求前本地脱敏，Shell 命令有审批策略；部分能力（LSPosed 接管系统语音助手、动态 Hook）需 Root。提供 Android APK/iOS IPA 下载与源码构建。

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

- Phone-Use：无障碍树+截图自动化，Shizuku 后台虚拟屏运行
- 双向 MCP：可连接外部 MCP 服务，也可将手机暴露为 MCP 服务器
- CodeMode：QuickJS 沙箱与 BM25 渐进式工具发现以降低 token 消耗
- LSPosed 接管 Breeno/XiaoAi 系统语音助手（需 Root）

## 适用场景

- 用自己的 API key 在手机上运行 Agent 并跨应用执行任务
- 把手机作为 MCP 服务器接入外部编码 Agent
- 通过语音助手接管让系统语音指令交给 Agent 处理
- 设备端运行 Python/Shell 并 SSH 连接远程开发机

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `0fe391173cd9` · [字段定义](../../DATASET.md)*
