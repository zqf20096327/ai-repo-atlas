# study8677/architecture-copilot

⭐ 90 · Python · MIT · 推送 2026-10-27 · [GitHub](https://github.com/study8677/architecture-copilot) · 个人维护 · 中文 README

**给 Claude Code/Cursor/Codex 用的架构引导 skill：写码前想清楚架构**

以 SKILL.md 提示词形式分发的『架构副驾』skill，装入 Claude Code / Cursor / OpenAI Codex 等工具后，通过八阶段（0-7）的持续深度提问引导用户在设计前厘清业务范围、规模估算、质量属性取舍与关键决策，最终收敛出架构图、数据模型、ADR 决策记录、瓶颈预警与演进路线；也支持对已有仓库先读代码与配置再输出有证据的架构判断。方法论改编自 awesome-architecture，附评测语料、结构检查脚本与 CI 验证。分发形态为文件复制，需宿主 AI 编程工具配合运行。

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

- 八阶段引导流程（灵魂六问、信封背面估算、反挑战）
- 产出架构图、数据模型、ADR、瓶颈预警与演进路线
- 已有项目先读代码取证，输出『已观察/推断/未知』证据表
- 同一 skill 覆盖 Claude Code/Cursor/Codex 三种宿主形态

## 适用场景

- 开新项目时在写代码前梳理架构并沉淀 ADR
- 接手陌生仓库时从代码还原架构并获取改进建议
- 技术债排序与架构演进评审
- 用自带评测语料校验 skill 行为变化

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: > 一个给 **Claude Code / Cursor / OpenAI Codex** 用的「架构共创 + 真实仓库体检」skill。
> L24: 它遵循一套固定的引导流程(改编自 awesome-architecture 的「灵魂六问」与「八步设计法」):
> L65: |**Claude Code**|`skills/architecture-copilot/SKILL.md`|`~/.claude/skills/` 或项目 `.claude/skills/`|

## 星数曲线

```mermaid
xychart-beta
    title "study8677/architecture-copilot 星数(近 10 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-19", "2026-11-29"]
    y-axis "stars" 84 --> 91
    line [85, 86, 87, 85, 90, 89, 90, 89, 90, 90]
```

2026-10-27 85 → 2026-11-29 90（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `afe6a9affd55` · [字段定义](../../DATASET.md)*
