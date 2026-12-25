# edvardgrishin27/nativeprompt

⭐ 137 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/edvardgrishin27/nativeprompt) · [官网](https://pypi.org/project/nativeprompt/) · 个人维护

**按各厂商官方规则检查提示词并给出修改建议的 CLI**

本地运行的 Python CLI：识别当前使用的模型或运行环境，按该厂商官方提示词规则检查用户的 prompt 与 agent 指令文件（CLAUDE.md/AGENTS.md 等），输出修改建议并附厂商文档链接。内置 7 个模型家族的规则，每周 CI 对照 69 页文档校验差异，由人工修订。无模型参与、无 API key、离线运行，基于模板检测器，不确定处用占位符标注。提供 improve/audit/migrate/rules/update 等命令，可作为 Claude Code、Codex、Gemini CLI 等环境的技能安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按模型家族（7 个）匹配厂商官方提示词规则并附文档链接
- 每周对照 69 页厂商文档校验规则差异，人工修订
- 离线本地运行，无 API key，不发送 prompt
- 支持 Claude Code/Codex/Gemini CLI/Antigravity/DeepSeek Harness 集成

## 适用场景

- 写 prompt 前检查是否违反所用模型的官方建议
- 迁移模型时查看哪些提示词规则发生变化
- 审计项目内的 agent 指令文件是否符合厂商规则

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L76: 1. **Определяет модель.** Берет `--model`, иначе ищет признаки сессии Claude Code или Codex,
> L86: Внутри нет модели. Разбор идет локально, без API-ключей и без отправки промпта в сеть.

## 星数曲线

```mermaid
xychart-beta
    title "edvardgrishin27/nativeprompt 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-25"]
    y-axis "stars" 128 --> 138
    line [129, 130, 134, 135, 137, 137]
```

2026-11-26 129 → 2026-12-25 137（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `64e229707638` · [字段定义](../../DATASET.md)*
