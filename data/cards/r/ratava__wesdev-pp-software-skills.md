# ratava/wesdev-pp-software-skills

⭐ 19 · HTML · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/ratava/wesdev-pp-software-skills) · [官网](https://wesdev.com.au/skills) · 个人维护

**面向 agent 的 VideoExpress 多镜头 AI 视频脚本策划技能包**

遵循开放 Agent Skills 标准的技能仓库：将歌曲、故事或旁白转化为逐镜头提示词包（起始图提示、VE multishot 视频提示、时序与 QC 检查清单）。覆盖项目 intake 问答、67 种 Create Mode 风格表、跨镜头连续性、对白与口型同步、失败模式修复等参考资料，按需由 agent 读取。为 Claude/ChatGPT/Grok/Gemini/DeepSeek 各提供一份构建及安装指南，仓库可同时作为插件市场添加；附两个配套技能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一技能提供 Claude 与平台中立 ChatGPT 构建两份，含各平台安装指南
- 67 个 Creative mode 风格表，每份含风格锚点与已知失败项
- multishot 提示词模板与失败→原因→规则对照表
- 含 Claude in Chrome 驱动 VideoExpress 网页操作的工作流说明

## 适用场景

- 为 AI 视频工具逐镜头策划多镜头视频脚本
- 在多个 agent 平台上安装同一套视频提示词方法论
- 排查生成视频中的动作漂移、场景变化等失败模式

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L1: # VideoExpress Scripting — an Agent Skill
> L3: An Agent Skill for planning and scripting multi-clip AI videos in **VideoExpress 3.5 and later** by PaulPonna.com. I
> L20: The skill follows the open Agent Skills standard, so the same core method runs in Claude, ChatGPT, Grok, Gemini and

## 星数曲线

```mermaid
xychart-beta
    title "ratava/wesdev-pp-software-skills 星数(近 3 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 15 --> 20
    line [16, 17, 19]
```

2026-12-19 16 → 2026-12-21 19（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `6c75175af704` · [字段定义](../../DATASET.md)*
