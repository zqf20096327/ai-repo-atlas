# mickpletcher/AI-Skills

⭐ 25 · Python · MIT · 推送 2026-11-04 · [GitHub](https://github.com/mickpletcher/AI-Skills) · 个人维护

**多平台 AI 技能库：为 Claude/ChatGPT/Copilot 等提供可复用技能**

按平台组织的 AI 技能共享仓库：已发布技能存放于各平台文件夹（claude/、openai/chatgpt/、microsoft/copilot/、cursor/ 等），每项技能含 README 与主源文件（SKILL.md 或 instructions.md），用户按各平台的粘贴/导入步骤将技能复制进 Claude、ChatGPT 自定义 GPT、Copilot 指令面、Cursor 规则等。目录含 35 个 Claude 技能及跨平台示例，提供 catalog.json 机器可读清单与 SHA256 校验；Gemini/Perplexity/Amazon Q/Grok 为保留区域，尚无已发布技能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 6 个平台组织技能，各含源文件与 README
- 35 个 Claude 技能 + Copilot/Cursor 等平台示例
- catalog.json 机器可读清单与 SHA256SUMS 包校验
- master-skills/ 与 generated/ 区分正式源与评审候选

## 适用场景

- 为 Claude 查找并导入 .skill 打包技能
- 把技能指令粘贴进 ChatGPT 自定义 GPT 或 Custom Instructions
- 在 Copilot 或 Cursor 中复用编码规则类技能

## 场景标签

`提示工程` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L8: A shared home for AI skills organized by platform. Shipped skills live under their platform folders; `master-skills/
> L247: The separate canonical candidate catalog covers all 35 Claude skills plus an example. Four-target generated bundle

## 星数曲线

```mermaid
xychart-beta
    title "mickpletcher/AI-Skills 星数(近 7 点)"
    x-axis ["2026-11-06", "2026-11-10", "2026-11-14", "2026-11-20", "2026-11-28", "2026-11-30", "2026-12-06"]
    y-axis "stars" 19 --> 26
    line [20, 21, 22, 23, 24, 25, 25]
```

2026-11-06 20 → 2026-12-06 25（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-28 · 置信度 high · 依据 README sha `33a5912fc2f7` · [字段定义](../../DATASET.md)*
