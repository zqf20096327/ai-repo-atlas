# lowenbjer/claude-terse

⭐ 59 · Python · MIT · 推送 2026-11-14 · [GitHub](https://github.com/lowenbjer/claude-terse) · [官网](https://github.com/lowenbjer/claude-terse#readme) · 个人维护

**Claude Code 插件：让回复去掉冗长文风、直接给答案**

一个 Claude Code 插件，通过输出样式（output style）加载一套 22 条写作规则与 18 个改写示例，约束回复结构：先一句答案，再列表或表格，至多一句注意事项即止；去除第一人称、口号、比喻、加粗引导句等文风模式，聊天回复默认限 150 词。规则同时作用于子代理与提交信息等输出，并通过 UserPromptSubmit 钩子在长会话中每轮附加压缩版规则文本。附带状态栏上下文占用仪表脚本。安装走 Claude 目录或插件市场命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 22 条写作规则 + 18 个 before/after 改写对，以 output style 形式注入系统提示
- UserPromptSubmit 钩子每轮附加 576 字符压缩规则，应对长会话风格漂移
- SubagentStart 钩子使子代理获得同一规则文本
- 提供状态栏上下文占用仪表（/terse:install-meter 安装）

## 适用场景

- 觉得 Claude Code 回复太啰嗦、想要每次直接给结论
- 长会话中保持回复格式一致
- 降低长对话的输出 token 消耗

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L91: The rules ship as an output style. It applies while the plugin is enabled and is part of the main agent's system pr
> L79: /plugin marketplace add lowenbjer/claude-terse

## 星数曲线

```mermaid
xychart-beta
    title "lowenbjer/claude-terse 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-11", "2026-11-15", "2026-11-22", "2026-11-25", "2026-11-26", "2026-12-05"]
    y-axis "stars" 51 --> 60
    line [52, 53, 54, 55, 57, 58, 59, 59]
```

2026-11-02 52 → 2026-12-05 59（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `5c9f1a9b8628` · [字段定义](../../DATASET.md)*
