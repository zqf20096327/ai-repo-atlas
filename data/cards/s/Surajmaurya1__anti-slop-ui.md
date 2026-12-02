# Surajmaurya1/anti-slop-ui

⭐ 3 · Python · MIT · 推送 2026-11-25 · [GitHub](https://github.com/Surajmaurya1/anti-slop-ui) · [官网](http://easyui.site/skill) · 个人维护

**给 AI 编码 agent 的前端设计技能，避免通用 AI 风格 UI**

以 Markdown 形式分发的 Agent Skill，附带两个 Python 辅助脚本，为 AI 编码 agent 提供一套前端设计流程：通过问答收集产品与受众信息、撰写设计简报并设审批关卡、在 12 种风格方向中做有依据的视觉决策；默认仅允许视觉层修改，diff_guard.py 脚本以启发式方式标记触碰逻辑/路由/API 的改动，contrast.py 计算 WCAG 对比度。通过 Vercel Skills CLI 或手动解压 ZIP 安装，明确说明除 Claude Code 外未独立验证其他 agent 兼容性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 种任务工作流（新建/重设计/审计/修 AI slop 等），各有独立编辑权限范围
- 12 种风格方向目录与设计令牌指引，项目已有令牌优先
- 仅视觉修改保护：diff_guard.py 启发式标记逻辑/路由/API 改动
- WCAG 2.2 AA 对比度校验脚本 contrast.py

## 适用场景

- 让 agent 重设计已有界面时避免默认模板风格
- 审计现有 UI 中的通用 AI 生成样式
- 在保持功能不变的前提下优化组件与响应式布局

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **A design skill for AI coding agents that makes frontend interfaces look deliberately designed for *this* product —
> L5: Anti-Slop UI is a portable Agent Skill written as Markdown, with two small Python helpers. It gives an agent a worki
> L109: The repository ships a standard `SKILL.md` with YAML frontmatter and no agent-specific hooks. Claude Code is the o

## 星数曲线

```mermaid
xychart-beta
    title "Surajmaurya1/anti-slop-ui 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-30 3 → 2026-12-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `fee46e38b8cf` · [字段定义](../../DATASET.md)*
