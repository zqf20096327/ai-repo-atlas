# yaniv-golan/pretext-skill

⭐ 14 · JavaScript · MIT · 推送 2026-11-09 · [GitHub](https://github.com/yaniv-golan/pretext-skill) · 个人维护

**教 AI agent 正确使用 pretext 文本度量库的技能包**

面向 AI agent 的技能（skill），内容为 @chenglou/pretext TypeScript 库的使用知识：覆盖 12 个核心函数与 5 个 rich-inline 函数的 API 用法、行高像素单位等易错点、0.0.x 到 1.0 迁移、排版精度与集成/创意模式。以 Agent Skills 标准发布，可上传 zip 或经插件市场/CLI/npx 安装到 Claude 系产品、Codex CLI、Cursor、Manus、ChatGPT 等工具，agent 在遇到相关问题时自动激活并按知识指导开发者。跟踪 pretext 1.0.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 pretext 17 个函数的 API 用法与参数顺序
- 包含 lineHeight 像素单位、font 加载等关键易错点说明
- 提供 0.0.x→1.0 迁移检查流程
- 兼容 Agent Skills 标准，支持 Claude Code 插件市场与 npx skills 安装

## 适用场景

- 让 coding agent 正确调用 pretext 度量文本而不触发 reflow
- 让 AI 助手协助把项目从 pretext 0.0.x 迁移到 1.0
- 查询虚拟滚动、文字环绕障碍等集成写法

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L13: An AI agent skill that helps developers use **@chenglou/pretext** — a TypeScript library that predicts line breaks 
> L30: This skill teaches AI agents how to use pretext correctly. Tracks `@chenglou/pretext` 1.0.0.
> L15: Uses the open Agent Skills standard. Works with Claude Desktop, Claude Cowork, Claude Code, Codex CLI, Cursor, Wind

## 星数曲线

```mermaid
xychart-beta
    title "yaniv-golan/pretext-skill 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-03 14 → 2027-01-02 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `100504f37558` · [字段定义](../../DATASET.md)*
