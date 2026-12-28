# illien-dev/sharur

⭐ 13 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/illien-dev/sharur) · 个人维护

**为 Claude Code 提供极简输出的单文件 output style，降低 token 与成本**

一个面向 Claude Code 的 output style，内容为一段电报体指令（≤2 行、≤25 词、逐项单行、无客套语），安装为 ~/.claude/output-styles/sharur.md 后在 /config 中选择即可生效。作者以 13 个任务、每任务 3 次运行对比内置 Concise 风格，报告中等编码任务成本中位数低 21%、阅读词数少 54%，隐藏测试全部通过；并说明大任务节省更小、仅在 Opus 5.5 上测量过。仅一个 Markdown 文件，无二进制、hook、代理或遥测。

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

- 单 Markdown 文件安装，无 hook、代理、账号或遥测
- 自测基准：中等任务成本较 Concise 低 21%，词数少 54%
- 每请求约减少 330 个输入 token（指令文本比 Concise 更短）
- 可与 ponytail 同时使用，二者作用对象不重叠

## 适用场景

- 在 Claude Code 订阅额度内让每个任务消耗更少 token
- 阅读更短的代码修改回复
- 想替代内置 Concise 风格时切换 output style

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L7:  An output style for Claude Code that answers in one or two lines, with no greeting or filler,
> L13:  Claude Code output style
> L55: Telegraphic: drop filler, keep grammar. <=2 lines, <=25 words. Bigger result: one short line per item, every item a

## 星数曲线

```mermaid
xychart-beta
    title "illien-dev/sharur 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-26", "2026-12-28"]
    y-axis "stars" 10 --> 14
    line [11, 12, 13, 13]
```

2026-12-02 11 → 2026-12-28 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `8da83b25262e` · [字段定义](../../DATASET.md)*
