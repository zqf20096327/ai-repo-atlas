# Grolea-HQ/paperclip-blueprints

⭐ 19 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Grolea-HQ/paperclip-blueprints) · [官网](https://grolea.com/paperclip-blueprints) · 组织维护

**为 Paperclip 用户从 Markdown 简报生成合规 agent 公司包**

将公司简报（身份、目标、约束、运营规范）转换为符合 paperclip/v1 与 agentcompanies/v1 模式的目录包，可直接导入 Paperclip。提供两种运行方式：作为 Claude skill 在会话内运行（无需 API key），或作为独立 CLI 调用 Anthropic API（约 $1–3/包）。内置校验器检查 schema、第 10/12 节设置落盘、第 11 节规范在生成文件中的覆盖度；同一简报生成结果确定。需 Python 3.11+、uv 及一个 Paperclip 实例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 生成符合 paperclip/v1 与 agentcompanies/v1 模式的公司包并经校验器验证
- 两种运行方式：Claude skill（会话内）与 CLI（调用 Anthropic API）
- 规范条目覆盖度检查（carried/thin/missing/coverage unknown 四级判定）
- routine 时间从任务 slug 确定性推导，同一简报产出相同调度

## 适用场景

- 把一份公司简报快速转成可导入 Paperclip 的完整组织包
- 在 Claude Code 中用自然语言起草并迭代公司简报
- 对比同一简报生成的两个包在实体、设置与规范覆盖上的差异

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L7: Turn a company brief into a complete, importable **Paperclip company bundle**: a directory of files conforming to th
> L132: The CLI runs the whole pipeline unattended and calls the Anthropic API itself.
> L173: - Python 3.11+, Typer (CLI), Pydantic v2 (validation), Jinja2 (templating), ruamel.yaml (YAML round-trips)

## 星数曲线

```mermaid
xychart-beta
    title "Grolea-HQ/paperclip-blueprints 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-21", "2027-01-02"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-12-04 18 → 2027-01-02 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `bf519bd9ff75` · [字段定义](../../DATASET.md)*
