# trustabl/agent-reliability-skills

⭐ 69 · JavaScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/trustabl/agent-reliability-skills) · 组织维护

**为 agent 仓库生成编码前可靠性技能的 MCP 服务器**

Trustabl Forge 的 MCP 服务器：读取仓库的依赖清单（package.json、pyproject.toml、requirements.txt、go.mod 等），识别所用 agent SDK，按 Trustabl 检测规则为这些 SDK 生成一份 SKILL.md，供 agent 在写代码时应用规则，而非事后在扫描中发现问题。技能按仓库生成，随依赖与规则更新。支持 Claude Code 插件、Claude Desktop、Cursor、PyPI、CLI、GitHub Actions 等多种入口，首次调用后可离线缓存运行，文件仅在指定 output_path 时写入且不覆盖手写文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取依赖清单识别 agent SDK，按仓库生成对应 SKILL.md
- 九种入口：MCP Registry、npm、Claude Code 插件、Cursor、PyPI、CLI、GitHub Actions 等
- 下载的 analyzer 二进制经 checksums.txt 校验后缓存，后续可离线运行
- 只覆盖手写文件，不覆盖非 Forge 生成的 SKILL.md

## 适用场景

- 为使用 Claude Agent SDK/LangChain 等框架的仓库生成编码前可靠性规则
- 通过 GitHub Actions 在每次推送时保持技能与依赖同步
- 在 Codex、Gemini CLI 等读取 SKILL.md 的 agent 中安装该技能

## 场景标签

 · 领域:AI 开发工具/agent 可靠性

## 证据(README 行号)

> L5: Agent Reliability Skills is the MCP server for Trustabl Forge. It writes a pre-coding reliability skill for **your**
> L7: `go.mod` and others), finds the agent SDKs it uses, and builds a `SKILL.md` from Trustabl's detection rules for
> L52:  Scanning agent code instead? Agent Reliability Analyzer has twelve more front doors.

## 星数曲线

```mermaid
xychart-beta
    title "trustabl/agent-reliability-skills 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-11-27", "2026-12-06", "2026-12-10", "2026-12-19"]
    y-axis "stars" 61 --> 70
    line [62, 68, 67, 68, 69, 69]
```

2026-11-21 62 → 2026-12-19 69（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `30f4911066b1` · [字段定义](../../DATASET.md)*
