# D0shi-Eng/AI-Engineering-Skills

⭐ 4 · Python · 推送 2026-11-28 · [GitHub](https://github.com/D0shi-Eng/AI-Engineering-Skills) · 个人维护

**为 Claude 提供的 300 个跨 15 个工程领域的 Agent Skills 库**

遵循 Claude Agent Skills 格式的技能库，覆盖软件工程、AI 模型、训练与推理、Agent/MCP、安全、硬件、科研、媒体、商业等 15 个类别共 300 个技能；每个技能为含 SKILL.md 与 YAML frontmatter 的独立文件夹，采用渐进式披露机制，包含 Workflow、Verification（PASS/FAIL/NOT_RUN）、Pitfalls、Ground rules、Output 五个固定部分。提供 Windows PowerShell 安装脚本与手动复制两种安装方式，附触发准确率与任务质量评测脚本及结果。支持阿拉伯语目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 300 个技能按 15 个工程类别组织，含 SKILLS-MANIFEST.json 机器可读清单
- 每个技能含 5–7 步 Workflow、3 项可执行验证与 3 条常见错误
- 附触发准确率（held-out 60/60）与任务质量（86→99）评测方法与数据
- 支持自动激活、/命令显式调用与按名称调用三种使用方式

## 适用场景

- 为 Claude Code 按领域挑选并安装工程类技能
- 调试失败测试时让 systematic-debugging 技能接管排查流程
- 构建 MCP 服务器或训练本地模型时参考对应技能步骤
- 用阿拉伯语撰写正式商务文件

## 场景标签

`提示工程` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L8: **A library of 300 professional Agent Skills for Claude: software engineering, AI, agents, security, hardware, scien
> L21: This library follows the **Agent Skills format** used by Claude (Claude Code and the Claude app). Each skill is a s
> L70: The full list with Arabic descriptions is in CATALOG-AR.md; machine-readable data is in SKILLS-MANIFEST.json.

## 星数曲线

```mermaid
xychart-beta
    title "D0shi-Eng/AI-Engineering-Skills 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-06"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-11-30 3 → 2026-12-06 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `1f957eb97bfe` · [字段定义](../../DATASET.md)*
