# BrokkAi/muse-acp

⭐ 31 · Rust · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/BrokkAi/muse-acp) · [官网](https://github.com/BrokkAi/muse-acp/releases/latest) · 组织维护

**让 ACP 编辑器通过现有 Muse Code 订阅使用编码代理**

一个无运行时依赖的 Rust 适配器，在支持 Agent Client Protocol (ACP) 的编辑器（Zed、JetBrains IDE 等）与 Meta Muse Code 之间做协议桥接：向编辑器侧使用官方 Rust SDK 实现 ACP v1/v2，向 Muse 侧通过 muse-msp-client 访问原生 MSP 协议，保留 Muse 自身的会话引擎、认证与审批流程。提供 per-session 的 Auto-review 审批代理（由第二个 Muse 会话输出 ALLOW/DENY 判定）、Read-only 与 Plan 模式、环境变量配置与一键注册编辑器设置。独立社区项目，与 Meta 无关联。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 Rust 二进制，无运行时依赖，支持 ACP v1/v2，覆盖 macOS/Linux/Windows
- Auto-review：将权限请求交给只读、不落盘的评审代理会话判定 ALLOW/DENY
- muse-acp install / install-intellij 一键写入 Zed 与 JetBrains 配置，带备份与原子替换
- Read-only 与 Plan 模式由 Muse 侧 --disable-write --disable-shell 强制执行

## 适用场景

- 在 Zed 或 IntelliJ 中复用现有 Muse Code 订阅进行 AI 编码
- 为 MCP 客户端生态接入 Muse 作为编码代理
- 需要自动审批工具调用但保留高风险动作人工边界的团队

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: `muse-acp` is a bridge between editors that speak the
> L18: The adapter is one small Rust binary with no runtime dependencies. It supports
> L42: > `muse-acp` is an independent community project. Muse Code and Muse Spark are

## 星数曲线

```mermaid
xychart-beta
    title "BrokkAi/muse-acp 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-12-09", "2026-12-13", "2026-12-19"]
    y-axis "stars" 27 --> 32
    line [28, 29, 30, 31, 31]
```

2026-11-20 28 → 2026-12-19 31（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f8d79135d7a9` · [字段定义](../../DATASET.md)*
