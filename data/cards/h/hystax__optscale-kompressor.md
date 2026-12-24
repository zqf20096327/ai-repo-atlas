# hystax/optscale-kompressor

⭐ 101 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/hystax/optscale-kompressor) · 组织维护

**为编码 agent 压缩 prompt、降低 API 账单的本地代理**

以单个 Rust 二进制运行的本地代理，置于编码 agent（Codex、Claude Code、opencode、aider、Cursor）与模型 provider 之间：删除 agent 每轮重复发送的工具输出、维持 prompt cache 以降低账单，或以压缩换取更多上下文空间；README 称在 Terminal-Bench 2.1 上测量账单降幅约 20%+。`wrap` 按会话包装 agent，`setup` 永久配置全部 agent；提供 install.sh、各平台系统包与 Cargo 源码构建，支持 Linux/macOS/Windows/FreeBSD。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 Rust 二进制本地运行，确定性压缩，不含模型
- 对 Claude Code 维持 prompt cache 并提供 keep-warm 与自适应 TTL 配置
- wrap 支持 codex/claude/opencode/aider/cursor，setup 可一次性配置所有 agent
- 为 Claude Desktop Code tab 提供 TLS 拦截代理，并以 MCP server 形式提供 retrieve 工具

## 适用场景

- 降低 Codex/Claude Code 的 API 账单
- 在订阅额度内为 agent 腾出更多上下文空间
- 统一配置多台机器上所有编码 agent 走压缩代理

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: OptScale Kompressor sits between a coding agent and its model provider. It
> L26: `wrap` also knows `claude`, `opencode` and `aider`. When the session ends it
> L137: then points Claude Code, Codex and opencode at it — the CLIs and the desktop

## 星数曲线

```mermaid
xychart-beta
    title "hystax/optscale-kompressor 星数(近 18 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 70 --> 103
    line [72, 74, 75, 76, 77, 79, 85, 86, 87, 89, 91, 93, 94, 95, 96, 97, 100, 101]
```

2026-11-26 72 → 2026-12-24 101（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `2862d88ba48b` · [字段定义](../../DATASET.md)*
