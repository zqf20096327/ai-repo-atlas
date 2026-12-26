# inaiat/arbitra

⭐ 3 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/inaiat/arbitra) · [官网](https://inaiat.github.io/arbitra/) · 个人维护

**把代码评审反馈沉淀为可复用工程标准的 Rust CLI 与 MCP 服务器**

Rust 编写的单二进制 CLI 与 MCP 服务器，将反复出现的工程反馈保存为 Markdown trait（.agents/traits/<name>.md），并据此审查人类与 AI 生成的代码。支持本地、MCP 与 CI 三种运行方式；评审以 Tree-sitter 保留语句完整性、用字面行引用验证 finding 位置，SQLite 持久化缓存与历史。零 API key 时可委托 codex/agy/claude CLI 后端，也可配置 openai-compatible 端点；输出支持文本、JSON、SARIF 2.1.0 与交互式 HTML。需 Git 仓库环境使用 diff/staged 检查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Markdown trait 格式（YAML frontmatter）沉淀工程标准并纳入版本控制
- 零 API key 的 SSO 后端：codex/agy/claude CLI 委托，含防递归守卫
- Tree-sitter 分块与 verified 字面引用定位（verified/ambiguous/unmatched 状态）
- 输出 SARIF 2.1.0/JSON/HTML，SQLite 缓存与本地历史，无遥测

## 适用场景

- 在 PR 评审中反复出现的规则沉淀为 trait，供后续检查自动套用
- CI 中对 Git diff/staged 内容做 trait 合规检查并以 SARIF 输出
- 通过 MCP 在 Codex/Claude Code 等客户端中跨仓库复用同一套 trait

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L9: `arbitra` is a fast, standalone Rust CLI and MCP server that turns recurring engineering feedback into version-contr
> L27: - **Zero-API-key SSO backends** — delegate structured evaluation/reconciliation directly to your authenticated **`c
> L31: - **CLI for humans & CI** — review files, Git changes or staged content in human-readable text (with clickable `pat

## 星数曲线

```mermaid
xychart-beta
    title "inaiat/arbitra 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `fbc3bd27e0b3` · [字段定义](../../DATASET.md)*
