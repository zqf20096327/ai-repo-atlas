# devdiv07/shipyap

⭐ 3 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/devdiv07/shipyap) · 个人维护

**帮开发者把 GitHub 工作变成带证据引用的 LinkedIn/X 帖子**

从用户自己的公开 GitHub 仓库生成 LinkedIn 与 X 贴文草稿：先保存仓库证据快照，再由模型起草，引用需与仓库实际内容一致，并经第二模型事实核查，人工审阅批准后才可通过 Buffer 发布。草稿可用个人 author 声明支撑第一人称表述。默认走 Anthropic Claude API（README 记录约每篇 $0.15–0.20），也可将调用经本机 Claude Code 走 Claude Pro/Max 订阅。Windows 为首要目标平台，Linux 在 CI 中测试，macOS 未测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 草稿引用仓库证据，引用与仓库内容不符时阻止批准
- 生成后执行第二模型事实核查，人工审阅批准后才可发布
- 支持通过本机 Claude Code 以 Claude Pro/Max 订阅代替 API 计费
- 可配置 voice 样式文件与每周草稿上限、单次成本上限

## 适用场景

- 把自己的仓库工作整理成 LinkedIn/X 宣传帖
- build-in-public 过程中定期产出带出处的进展帖
- 需要每条声明都有仓库证据支撑的社交发布流程

## 场景标签

`AI 写作` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: Turn your GitHub work into LinkedIn (and X) posts you can back up: with repo citations, nothing
> L123: 2. Find candidate stories and draft one with a model, within the configured budget.
> L124: 3. Check citations and claims, and run a second-model fact check; show the results for review.

## 星数曲线

```mermaid
xychart-beta
    title "devdiv07/shipyap 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-07"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-05 3 → 2026-12-07 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `b69a66e28d02` · [字段定义](../../DATASET.md)*
