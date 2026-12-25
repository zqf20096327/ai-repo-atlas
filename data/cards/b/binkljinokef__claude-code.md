# binkljinokef/claude-code

⭐ 60 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/binkljinokef/claude-code) · [官网](https://binkljinokef.github.io/claude-code/) · 个人维护

**面向 Claude Code 用户的配置生成与技能审计 CLI**

一个 Python 命令行工具，为 Anthropic 的终端编码 agent Claude Code 提供配套管理功能：生成 CLAUDE.md 配置文件、按清单审计 skills、导出 hooks 配置。通过 git clone 源码并用 pip 安装依赖后以 python -m 方式运行 scan 子命令；README 声明无需 API key，定位为教育用途。附样例评分输出、同类项目快照列表与 bibtex 引用格式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从单一 CLI 生成 CLAUDE.md、审计 skills、导出 hooks 配置
- 无需 API key 即可运行
- 附带技能审计清单与评分样例输出
- 提供网站版 CLAUDE.md 构建器与 hooks 生成器

## 适用场景

- 为 Claude Code 项目初始化 CLAUDE.md 配置
- 按清单检查已有 skills 的质量
- 批量导出 hooks 配置供复用

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L9:  Claude Code toolkit: build CLAUDE.md files, audit skills and generate hook configs from one CLI.
> L38: **What is Claude Code?** — Anthropic's terminal coding agent; this CLI manages CLAUDE.md and skills.

## 星数曲线

```mermaid
xychart-beta
    title "binkljinokef/claude-code 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 7 --> 64
    line [11, 60, 60]
```

2026-12-21 11 → 2026-12-25 60（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `05e650505115` · [字段定义](../../DATASET.md)*
