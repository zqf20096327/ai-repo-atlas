# LegacyGH7/prompt-bar

⭐ 6 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/LegacyGH7/prompt-bar) · [官网](https://www.tiktok.com/@randomaimods) · 个人维护

**给 Claude Code/Codex 用户的提示词清理与改写插件**

为 Claude Code 与 Codex 提供的一个插件，在提示输入框上方（Claude Code：终端/桌面应用/VS Code）或侧边面板（Codex：ChatGPT 桌面应用）加入两个按钮：Fix Text 修正拼写语法并把多项请求拆成清单；Master prompt 把草稿改写成更完整的提示词，分 Standard/Advanced 两档模式。改写运行在用户自己的 Claude 计划额度上，结果由用户确认后自行发送。附用量环、缓存计时、Undo/Stop、配置项与版本更新机制。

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

- Fix Text 修拼写语法并将多项请求拆分为编号清单，不添加额外内容
- Master prompt 提供 Standard/Advanced 两档改写模式，Advanced 生成完整 brief
- 栏上显示 context/5h/7d/spend 用量与 cache 剩余分钟
- 支持 Claude Code 终端、桌面应用与 VS Code，并有一键更新与按 tag 回退

## 适用场景

- 发送前把随手打的潦草提问整理成清晰的提示词
- 把一句话草稿扩写成包含背景与验收标准的完整 brief
- 在 Claude Code 中直接查看用量额度与缓存状态

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: I type fast and my prompts come out messy, so I made two buttons for that. **Fix Text** cleans up what you typed. **
> L41: The buttons only change the text in the box. You read it and press Enter yourself. Fix Text and Master prompt run o

## 星数曲线

```mermaid
xychart-beta
    title "LegacyGH7/prompt-bar 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-29"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-27 6 → 2026-12-29 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `5a5dac67fc96` · [字段定义](../../DATASET.md)*
