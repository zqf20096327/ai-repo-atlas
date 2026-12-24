# conorbronsdon/avoid-ai-writing

⭐ 6,898 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/conorbronsdon/avoid-ai-writing) · [官网](https://chainofthought.show/go/avoid-ai-writing/) · 个人维护

**为 AI agent 提供的去 AI 腔写作审计与改写技能**

以目录式 skill 形式分发的写作工具：内置检测引擎按 78 个模式类别、116 条三级词替换表标记英文 AI 写作痕迹，并提供四种模式——改写（最多两轮编辑并验证）、仅检测、原位编辑（拒绝源码等结构化内容）、结构审计。通过 voice profile 控制语域，支持 --receipt 输出编辑记录，浏览器端可离线运行且文本不出浏览器。安装方式为 clone 到各 agent 的 skills 目录或插件市场；仅校准英文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 78 个模式类别与 116 条三级词替换表，检测目录由 CI 强制对齐
- 四种模式：改写/仅检测/原位编辑/结构审计，--iterate 控制编辑轮次上限
- 可选 voice profile（casual/professional/technical/warm/blunt）
- 浏览器 playground 离线运行，文本留在本地

## 适用场景

- 发布前清理博客或通讯稿中的 AI 写作痕迹
- 只标记不改写地快速扫描他人草稿
- 用自定义语料建立 Write Like Me 风格档案后统一润色

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: Audit & rewrite content to remove AI writing patterns. A practical skill for any AI agent. Supports detect-only and 
> L14: A portable writing skill for Claude Code, Codex, OpenClaw, Hermes, and any other agentskills.io-compatible agent. A
> L22: - **Detect** — flags AI patterns without rewriting. Shows which flags are real problems vs. judgment calls. Useful 

## 星数曲线

```mermaid
xychart-beta
    title "conorbronsdon/avoid-ai-writing 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 6028 --> 6977
    line [6107, 6311, 6347, 6380, 6404, 6423, 6447, 6491, 6509, 6531, 6541, 6566, 6587, 6627, 6658, 6677, 6696, 6705, 6733, 6747, 6778, 6797, 6822, 6841, 6856, 6861, 6898]
```

2026-11-25 6,107 → 2026-12-24 6,898（+791）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `96ebe0146fc5` · [字段定义](../../DATASET.md)*
