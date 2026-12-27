# wizstar-ai/d2c

⭐ 15 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/wizstar-ai/d2c) · [官网](https://d2c.baidu.com/) · 组织维护 · 中文 README

**给 AI 编程助手用的 Figma 设计稿还原 React/Vue 组件的 Skill**

以 SKILL.md 形式安装到 Claude Code / Codex 等 AI 编程助手中的设计转代码流程：AI 从 Figma 链接读取画板设计数据、复用项目已有组件与 Token 写代码，浏览器测量脚本（measure.py）截图并逐属性比对，按写死在脚本中的阈值输出 RESTORED / RESTORED_WITH_GAPS / NOT_RESTORED 结论，AI 不能自行宣布完成。支持 React 与 Vue 3，识别十余种 UI 组件库与样式方案，依赖 Python 3.9+、Node.js 18+ 与 Playwright Chromium 或本机 Chrome。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器实测逐属性比对，阈值写死在脚本中，结论不能由 AI 伪造
- L1→L4 四级组件选型，优先复用项目已有组件与 Token
- PRD 与大型 Figma 文件对照，自动生成需求与节点映射表
- 支持多画板批量拉取、并行波次规划与最多 3 轮定向修复

## 适用场景

- 把 Figma 画板还原为现有 React/Vue 项目中的可交互组件
- 按 PRD 在大型 Figma 文件中定位并批量还原多个页面
- 对照设计稿测量已有页面的还原度并修复差异
- 只读分析设计系统文件，导出颜色与字号清单

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: > 给 AI 编程助手用的 Figma 设计还原 Skill：在**你现有的** React / Vue 3 项目里，把设计稿写成可交互的真实组件，再用**真实浏览器测量**判断“到底还原了没有”。
> L71: |**AI 助手**|Claude Code、Codex CLI，以及其他支持 `SKILL.md` 规范、能执行终端命令的 AI 编程助手|
> L72: |**运行环境**|Python 3.9+（只依赖 `Pillow`）、Node.js 18+、Playwright Chromium 或本机已安装的 Google Chrome|

## 星数曲线

```mermaid
xychart-beta
    title "wizstar-ai/d2c 星数(近 4 点)"
    x-axis ["2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 4 --> 16
    line [5, 9, 15, 15]
```

2026-12-23 5 → 2026-12-27 15（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `73e1161b7f71` · [字段定义](../../DATASET.md)*
