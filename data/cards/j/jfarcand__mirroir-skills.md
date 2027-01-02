# jfarcand/mirroir-skills

⭐ 11 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/jfarcand/mirroir-skills) · [官网](https://mirroir.dev) · 个人维护

**为 mirroir-mcp 提供真机 iOS 自动化技能与模式的社区市场**

mirroir-mcp 的社区技能与模式集合：Skills 以 SKILL.md 描述多步 iOS 自动化流程（意图式步骤，AI 通过 OCR 定位元素并适应布局与语言），Patterns 以只读知识描述 UI 元素、屏幕原型与应用结构（APP.md）。内置个人助理、应用操作、移动测试、跨应用工作流四类技能，支持变量替换、条件分支、循环与 Replay 确定性重放。通过 Claude Code、GitHub Copilot CLI 插件市场安装，或 git clone 到技能目录。需要配合 mirroir-mcp 与真实 iPhone 使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SKILL.md 格式：意图式步骤描述，AI 经 OCR 定位元素并自适应屏幕
- 支持条件分支、repeat 循环（含 max 安全上限）与 ${VAR} 变量替换
- Replay 块可被 mirroir test/compile 确定性重放
- Patterns 三级粒度：元素、屏幕原型、应用级 APP.md

## 适用场景

- 让 agent 在自己 iPhone 上读日程、回邮件、整理消息
- 对 Expo/React Native 应用做登录流程与视觉回归冒烟测试
- 跨应用提取数据组合动作（如从日历读会议发到 Slack）

## 场景标签

`GUI 自动化` `工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5: Community marketplace of **patterns** and **skills** for mirroir-mcp — AI-driven automation for real iOS devices.
> L12: - **Skills** (imperative) — step-by-step flows the AI executes. Actions.
> L44: Skills describe multi-step iOS automation as **intents**, not scripts. Steps like "Tap Email" don't hardcode coordi

## 星数曲线

```mermaid
xychart-beta
    title "jfarcand/mirroir-skills 星数(近 3 点)"
    x-axis ["2026-12-19", "2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-19 10 → 2027-01-02 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `0ec3d54419a0` · [字段定义](../../DATASET.md)*
