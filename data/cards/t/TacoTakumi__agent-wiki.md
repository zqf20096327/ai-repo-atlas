# TacoTakumi/agent-wiki

⭐ 57 · Python · NOASSERTION · 推送 2026-11-03 · [GitHub](https://github.com/TacoTakumi/agent-wiki) · [官网](https://tacotakumi.github.io/agent-wiki/) · 个人维护

**给 AI agent 的 markdown 知识库：会话知识持久留存可检索**

Agent Wiki 是一个纯 markdown 文件构成的知识库（vault），配一个 awiki CLI：agent 会话开始前先检索 wiki、学到东西后写回。支持文件/URL/PDF/EPUB 摄取为带 sha256 溯源的页面，ripgrep 支持的多词搜索，hook 自动摄取 Claude Code/pi/OpenCode 会话，并在每次提交提示词时自动推送相关页面。通过 HTTP 网络服务器多机共享同一 vault，按用户分配读/写/管理员权限。需 Python 3.10+，无数据库依赖，兼容 Google OKF 格式约 80% 的规范。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 markdown + YAML frontmatter + wikilinks，无数据库，可用 grep/Obsidian 直接操作
- 每次摄取写 sha256 溯源 sidecar，raw 源不可变，编辑走 reingest 并以 diff 报告漂移
- hook 机制自动摄取 Claude Code/pi/OpenCode 会话并在每次提示词时注入相关页面
- awiki serve 通过 HTTP 共享 vault，远程机器用同一 CLI 透明访问，带 per-vault 角色授权

## 适用场景

- 让编码 agent 跨会话保留积累的调试与决策知识
- 把网页、PDF、会话记录统一归档进一个可检索的 wiki
- 在多台机器/团队之间共享同一份 agent 知识库

## 场景标签

`Agent 记忆` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L9: **AI agents earn hard-won knowledge in every conversation, then lose it the moment
> L16: One small CLI (`awiki`) is the only door in, so the same commands work whether the
> L164: Agents reach the vault through a single, narrow door: the `awiki` CLI. That

## 星数曲线

```mermaid
xychart-beta
    title "TacoTakumi/agent-wiki 星数(近 6 点)"
    x-axis ["2026-10-27", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-20", "2026-11-29"]
    y-axis "stars" 17 --> 60
    line [20, 44, 20, 56, 57, 57]
```

2026-10-27 20 → 2026-11-29 57（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `db5f1eff1de0` · [字段定义](../../DATASET.md)*
