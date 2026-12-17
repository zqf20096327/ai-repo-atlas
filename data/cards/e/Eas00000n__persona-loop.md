# Eas00000n/persona-loop

⭐ 187 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/Eas00000n/persona-loop) · 个人维护 · 中文 README

**给 AI 角色调人设的 agent skill：盲审循环改到像人说话**

一个可安装在 Claude Code、Codex 等 agent 中的 skill，用于迭代调试 AI 角色人设：用上线模型生成数百条回复，由看不到人设的 reviewer agent 盲审，定位人设中引发问题的句子并修改后循环；流程中插入真人盲测环节，支持标准/轻量两种模式，并内置新场景防过拟合检测。仓库附带完整实测数据、六个仅依赖 Python 标准库的独立脚本，以及人设写作经验文档。使用需提供角色模型的 OpenAI 兼容 API 环境变量。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 生成样本→盲审→改人设的循环流程，含防过拟合的新场景集
- 内置真人盲测环节（二选一与单条判断共 40 题），支持离线网页作答
- 六个脚本仅依赖 Python 标准库，可不通过 agent 单独运行
- 附带一次完整实测数据（examples/ali-catcafe）与结果解读文档

## 适用场景

- 给聊天机器人/角色扮演账号写或改人设，减少 AI 腔
- 检查现有人设在大量回复中暴露的口癖与套路
- 对比人设新旧版本，判断改动是否真的有效

## 场景标签

`提示工程` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L3: **把 AI 角色的人设调到「像个人在说话」的 agent skill，Claude Code、Codex 等都能用。** 中文 | English
> L71: 它会用到扮演角色的那个模型的 API（任何 OpenAI 兼容接口都行，DeepSeek、OpenAI、OpenRouter、本地 Ollama），用三个环境变量给它：`PERSONA_BASE_URL`、`PERSONA_MOD

## 星数曲线

```mermaid
xychart-beta
    title "Eas00000n/persona-loop 星数(近 9 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 70 --> 196
    line [80, 138, 165, 173, 175, 178, 181, 185, 186]
```

2026-12-07 80 → 2026-12-17 186（+106）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `0050050a9849` · [字段定义](../../DATASET.md)*
