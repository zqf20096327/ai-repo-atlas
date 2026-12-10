# baihui-ai/agent-tech-diagram

⭐ 4 · JavaScript · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/baihui-ai/agent-tech-diagram) · 组织维护 · 中文 README

**为 AI Agent 提供确定性技术图表生成的 Skill 与 CLI**

面向 AI Agent 和工程团队的图表生成引擎：Agent 输出紧凑 JSON 事实模型（节点、边界、带 sources/evidence 的关系），引擎本地计算布局、避障路由、CJK 换行与排版，经 fontkit 与 resvg 无浏览器渲染 SVG/PNG。内置 41 条语义 lint 规则做零编造内容校验，12 主题与文案改动零 token 重渲染。要求 Node.js ≥22，可选 Playwright 用于 DOM/WCAG 校验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 18 种图表类型 × 12 主题，JSON IR 与渲染完全解耦、结果确定
- 无浏览器渲染：fontkit + resvg，内置 JetBrains Mono 与 Noto Sans CJK SC 字体
- 41 条本地语义 lint 规则，强制零编造与双源（PRD+代码）取材
- ELK/libavoid 正交避障路由与 6px 交叉桥接

## 适用场景

- 让 Claude Code 等 Agent 直接产出 C4/时序/流程图等工程图
- DDD 事件风暴到限界上下文的三步渐进推导建模
- CI 中用 --strict 模式拦截图表内容反模式
- 降低 Agent 输出图表的 token 消耗与重绘成本

## 场景标签

 · 领域:开发者工具/软件工程可视化

## 证据(README 行号)

> L7: A deterministic technical diagram Skill & CLI engine built for **AI Agents** and engineering teams — featuring **18 
> L28: Install as an **AI Agent Skill** in one command (works with **Claude Code, Cursor, Codex, Antigravity, OpenCode**, 

## 星数曲线

```mermaid
xychart-beta
    title "baihui-ai/agent-tech-diagram 星数(近 3 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-07 3 → 2026-12-10 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `23ce5ff82030` · [字段定义](../../DATASET.md)*
