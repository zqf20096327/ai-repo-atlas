# jubscodes/get-shit-pretty

⭐ 60 · JavaScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/jubscodes/get-shit-pretty) · [官网](https://gsp.jubs.studio/) · 个人维护

**为 AI 编程工具注入设计工程流程的 CLI 技能包**

以 npm 分发、在终端运行的技能包，安装后向 Claude Code 等 AI 编程工具提供双钻设计流程：品牌钻（简报→调研→策略→视觉识别→设计系统）与项目钻（范围→调研→设计→评审→构建→QA），产出 W3C 格式 design tokens、STYLE.md 等工件存于 .design/ 目录。内置 35 个风格预设与 7 个可独立运行的专家技能（色彩、字体、图标、可访问性等），通过 11 个专业 agent 并行执行构建。状态记录在 STATE.md 并支持会话恢复。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 35 个内置风格预设，支持模糊匹配生成 design tokens
- 7 个可独立运行的专家设计技能（OKLCH 色彩、字体、可访问性等）
- 11 个专业 agent 并行执行，round-robin 模型分配分摊速率限制
- 工件统一写入 .design/ 目录，STATE.md 自动恢复会话

## 适用场景

- 用 AI 编程工具构建应用时补齐品牌与设计系统流程
- 设计师将设计决策输出为 tokens 与组件规范而非 Figma 文件
- 对已构建界面做 Nielsen 启发式与 WCAG 2.2 AA 审计
- 已有品牌时做品牌审计并演进设计系统

## 场景标签

`提示工程` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Design engineering system for AI coding tools.**
> L101: These are the knowledge owners in GSP's two-layer architecture. Pipeline skills invoke them during orchestration, 
> L282: Pipeline skills own workflow — state management, phase gates, agent spawning. Expertise skills own domain knowledg

## 星数曲线

```mermaid
xychart-beta
    title "jubscodes/get-shit-pretty 星数(近 9 点)"
    x-axis ["2026-11-08", "2026-11-12", "2026-11-16", "2026-11-21", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-08"]
    y-axis "stars" 54 --> 61
    line [55, 56, 57, 58, 57, 58, 59, 60, 60]
```

2026-11-08 55 → 2026-12-08 60（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `361b5a0850a5` · [字段定义](../../DATASET.md)*
