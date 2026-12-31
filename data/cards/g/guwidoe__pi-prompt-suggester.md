# guwidoe/pi-prompt-suggester

⭐ 55 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/guwidoe/pi-prompt-suggester) · [官网](https://www.npmjs.com/package/@guwidoe/pi-prompt-suggester) · 个人维护

**pi 编码 agent 扩展：在每次回答后建议用户下一个 prompt**

以 pi 编码 agent 扩展形式安装的包，在每次助手回答完成后基于近期对话上下文与项目意图种子生成下一个 prompt 建议，以 ghost text 形式出现在空编辑器中，按空格或方向键接受。提供 TUI 设置界面，可自定义指令、建议/种子模型、思考级别与建议长度上限；支持项目级与用户级配置覆盖。模型不可用时发出一次警告并跳过建议，不自动切换模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于对话上下文与项目意图种子生成 next-prompt 建议，以 ghost text 显示
- 支持自定义建议/种子模型与 thinking 级别
- 项目级与用户级行为覆盖配置，存储于 Pi agent 数据目录
- 模型缺失时警告一次并跳过，不自动切换模型

## 适用场景

- 在 pi 中连续迭代编码任务时减少重复输入 prompt
- 让建议贴合当前仓库的工作内容
- 按项目自定义建议模型与行为参数

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: `pi-prompt-suggester` suggests the user's likely next prompt after each assistant completion.
> L11: - next-prompt suggestions as ghost text in the editor
> L16: ## Install

## 星数曲线

```mermaid
xychart-beta
    title "guwidoe/pi-prompt-suggester 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-30", "2026-12-31"]
    y-axis "stars" 53 --> 56
    line [54, 55, 55]
```

2026-12-02 54 → 2026-12-31 55（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `eb7b48907fc6` · [字段定义](../../DATASET.md)*
