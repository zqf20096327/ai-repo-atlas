# yuuichieguchi/MomongaCode

⭐ 5 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/yuuichieguchi/MomongaCode) · [官网](https://momongacode.com/) · 个人维护

**面向终端的 AI 编码 agent：以可验证边界管理上下文与安全**

MomongaCode 是运行于终端的开源 AI 编码 agent，核心围绕可验证边界构建：内置 Z3 SMT 求解器（WASM）验证权限规则与技能契约，附带 44 个 TLA+ 规格说明（已检查 2.84 亿+ TLC 状态），并用操作系统级沙箱（Seatbelt/bubblewrap/Windows MXC）配合 SNI 校验出口代理执行隔离。支持本地或托管模型接入，提供 /inspect 实时检视提示词 token、HMAC 封印的记忆系统、hooks 与 MCP 集成、会话内真实终端等功能。安装脚本提供 macOS/Linux/Windows 一键安装，二进制经 Ed25519 签名校验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 Z3 求解器与 44 个 TLA+ 规格做权限与契约验证
- OS 级沙箱与 SNI 校验出口代理、HMAC 执行账本
- 实时 token/缓存前缀检视与 provenance 封印记忆
- 支持 hooks（13 类事件）、MCP 与跨会话消息

## 适用场景

- 在终端中用本地或托管模型运行编码 agent
- 校验 Claude Code / OpenCode 配置文件的权限规则
- 在受限环境下以沙箱方式执行 agent 命令

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: MomongaCode is an open-source coding agent for the terminal built around **verifiable boundaries**: a built-in **Z3 
> L43: - **Built-in Z3 & TLA+ verification.** Prove permission rules, skill contracts, and taint reachability with Z3 (`/p

## 星数曲线

```mermaid
xychart-beta
    title "yuuichieguchi/MomongaCode 星数(近 4 点)"
    x-axis ["2026-12-05", "2026-12-14", "2026-12-17", "2026-12-19"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-05 3 → 2026-12-19 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `8d7ee7014eac` · [字段定义](../../DATASET.md)*
