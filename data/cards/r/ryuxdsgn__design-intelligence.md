# ryuxdsgn/design-intelligence

⭐ 279 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/ryuxdsgn/design-intelligence) · [官网](https://ryux.design) · 个人维护

**给 AI 编码 agent 装的设计技能：先问再做、不编造规则、可评审产出**

以 Claude Code、Codex、Cursor 等 agent 的技能形式安装，内容为一个技能目录（SKILL.md 路由 + 五个能力文件 + 知识模块），驱动 agent 按流程工作：理解产品、框定问题、探索两三个方案、对照简报评估、构建并评审、验证。附 npx 运行的 CLI：无 LLM、无 API key 的 Rust/WASM 规则扫描（可访问性、文案格式等，可接入 CI），以及基于 Playwright 的多宽度页面测量；--hook 可把发现回传给 agent。基准数据显示部分场景成本增至 1.5–7 倍，且插图基准曾失败后修复。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 技能路由五步工作流：理解→框定→探索方案→评估→构建评审并验证，含不发明数字等 Hard Gates
- 本地 scan 检查用 Rust 编写、以 WebAssembly 在 CLI 内运行，无需 LLM 与 API key，失败退出码 1 可用于 CI
- 通过 URL 在 320/390/1280px 渲染并测量横向滚动、对比度、点击目标尺寸与文字碰撞
- --hook 将扫描发现回传给 Claude Code/Codex/Cursor/OpenCode，由 agent 修复或写 ryux-ignore

## 适用场景

- 让编码 agent 在写 UI 前先澄清产品上下文，而不是编造费用、促销等业务规则
- 对现有页面截图或 URL 做设计评审与可访问性扫描
- 从简报或 Figma 文件生成 DESIGN.md，列出未决项而非假设
- 在 CI 中对前端代码做多宽度设计/可访问性回归检查

## 场景标签

 · 领域:前端/产品设计工具

## 证据(README 行号)

> L10: A design skill for AI agents. Your agent asks about the product before it designs, keeps what it does not know
> L87: Every task ends with a report of what was verified and what was not. The installer also offers a short setup
> L156: One skill folder, `ryux/`: a router (`SKILL.md`) that picks the step, five capability files, and the knowledge

## 星数曲线

```mermaid
xychart-beta
    title "ryuxdsgn/design-intelligence 星数(近 18 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 212 --> 285
    line [218, 219, 223, 246, 247, 248, 257, 259, 260, 263, 264, 266, 268, 269, 271, 270, 279, 279]
```

2026-12-02 218 → 2026-12-31 279（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `8b9b3ffa6500` · [字段定义](../../DATASET.md)*
