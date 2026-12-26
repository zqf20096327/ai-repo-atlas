# hystax/optscale-kompressor

⭐ 105 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/hystax/optscale-kompressor) · 组织维护

**压缩编码 agent 请求以降低 API 账单的本地代理**

用 Rust 编写的本地代理，部署在编码 agent 与模型提供方之间：移除 agent 每轮重复发送的工具输出，在 Claude Code 上维持提供方的 prompt 缓存，README 称在 Terminal-Bench 2.1 上测得账单下降约 20-22.7%。以单个二进制分发，覆盖 Linux/macOS/Windows/FreeBSD 多种安装包，支持 wrap codex/claude/opencode/aider/cursor 等命令按会话启用，或用 setup 持久化配置；确定性运行、不调用模型。限制：cursor-agent 因协议不可读被拒；Claude Desktop 的 Chat 标签页不适用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 Rust 二进制、本地确定性运行，无需模型调用
- wrap 命令按会话代理 codex/claude/opencode/aider 等 agent
- setup 持久化配置并支持 dry-run 预览与一键还原
- 对 Claude Desktop 采用本地 CA 的 TLS 拦截方式接入

## 适用场景

- 为 Codex/Claude Code 的 API 账单做成本优化
- 订阅额度下腾出更多可用上下文空间
- 统一为多台机器上的多个编码 agent 配置压缩代理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: OptScale Kompressor sits between a coding agent and its model provider. It
> L25: That starts the proxy, points Codex at it, runs Codex, and cleans up on exit.

## 星数曲线

```mermaid
xychart-beta
    title "hystax/optscale-kompressor 星数(近 19 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 71 --> 108
    line [74, 75, 76, 77, 79, 85, 86, 87, 89, 91, 93, 94, 95, 96, 97, 100, 101, 103, 105]
```

2026-11-27 74 → 2026-12-26 105（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `74207ae7984d` · [字段定义](../../DATASET.md)*
