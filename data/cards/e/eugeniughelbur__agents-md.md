# eugeniughelbur/agents-md

⭐ 16 · JavaScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/eugeniughelbur/agents-md) · [官网](https://eugeniughelbur.github.io/agents-md/) · 个人维护

**为仓库生成并安全维护 AI 编码代理读取的 AGENTS.md**

一个 CLI 与 Claude Code 技能：读取仓库中的 manifests、脚本、Makefile、git 历史、CI 与 .env.example 等事实来源，生成含命令、测试、代码风格、Git 工作流与三级 Boundaries 的 AGENTS.md，并可将 CLAUDE.md 符号链接到它。重运行只刷新 HTML 注释标记包裹且未被编辑的区块，无法探测到的事实留为存根而不编造。提供 --check/--scan/--fix-claude 检测并修复 Claude Code 跳过 AGENTS.md 的情况，可退出码 1 接入 CI。CLI 零依赖、无网络调用、无需 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 非破坏性重运行：仅刷新标记区块，手写内容永久保留
- 从不编造：探测不到的事实留为清晰存根
- symlink CLAUDE.md 到 AGENTS.md，一份文件被多工具读取
- --check/--scan 检测 Claude Code 静默跳过并以退出码接入 CI

## 适用场景

- 给新仓库一键生成符合跨工具标准的代理指令文件
- 排查 Claude Code 不读取 AGENTS.md 的原因并自动修复
- 在 CI 中批量扫描多个仓库的 AGENTS.md 覆盖情况

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5:  Generate and safely maintain an AGENTS.md for any repo. The cross-tool standard that AI coding agents read.
> L20: One `AGENTS.md` works across Codex, Cursor, GitHub Copilot, Gemini CLI, Aider, Windsurf, Zed, Devin, and more. Clau
> L51: **As a CLI (any repo, no API key, zero dependencies):**

## 星数曲线

```mermaid
xychart-beta
    title "eugeniughelbur/agents-md 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-04", "2026-12-27", "2026-12-29"]
    y-axis "stars" 12 --> 17
    line [13, 14, 15, 16, 16]
```

2026-11-30 13 → 2026-12-29 16（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `89b7b509999d` · [字段定义](../../DATASET.md)*
