# felipelobomotta-blip/book-genesis-studio

⭐ 184 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/felipelobomotta-blip/book-genesis-studio) · [官网](https://felipelobomotta-blip.github.io/book-genesis-studio/) · 个人维护

**依托自有 AI CLI 把一句话创意推进到 EPUB 成书的本地写作工作室**

本地编辑工作台与 8 阶段写作流水线：输入一句话创意后，经角色构建、章节大纲、起草、对抗审计、有界 A/B 修订到 EPUB 导出，运行在用户已有的 AI CLI（codex/claude 等）之上，无需 API 代理或 pip 安装，纯 Python 标准库零依赖。核心机制包括四读者盲评隔离、连续性台账、确定性 Prose X-Ray 文本遥测。也可作为插件安装到 16 种 agent CLI，并提供无头 CLI 控制器与 doctor/new/resume 命令。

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

- 8 阶段流水线：从创意催化到 EPUB 与编辑营销包导出
- 四类盲评读者在隔离上下文中评估，不见大纲与评分标准
- 确定性 Prose X-Ray 纯代码遥测（EN/PT-BR）测量对话比例与句式节奏
- 可安装为 16 种 agent CLI 的可移植技能插件，含无头 CLI 控制器

## 适用场景

- 把一句话小说创意推进到完整书稿并导出 EPUB
- 为已有草稿运行独立的盲读者评审面板
- 在 Codex/Claude Code 等 agent 中以插件方式写书

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: **Turn a one-line shower idea into an audited, EPUB-ready book — locally, on your own AI CLI.**
> L27: Your browser opens at `http://127.0.0.1:4173` (localhost-only). Drop a one-line shower idea, optionally **Shape int
> L94: python runner/installer.py install claude   # or: codex, opencode, hermes, openclaw, antigravity, cursor, ...

## 星数曲线

```mermaid
xychart-beta
    title "felipelobomotta-blip/book-genesis-studio 星数(近 17 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18"]
    y-axis "stars" 163 --> 184
    line [164, 165, 166, 168, 169, 170, 172, 173, 174, 175, 176, 177, 179, 180, 181, 183, 183]
```

2026-11-19 164 → 2026-12-18 183（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `d99a10cf44ca` · [字段定义](../../DATASET.md)*
