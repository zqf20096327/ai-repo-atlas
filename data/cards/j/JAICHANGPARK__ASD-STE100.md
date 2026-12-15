# JAICHANGPARK/ASD-STE100

⭐ 56 · JavaScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/JAICHANGPARK/ASD-STE100) · [官网](https://github.com/JAICHANGPARK/ASD-STE100#readme) · 个人维护

**把 ASD-STE100 简明技术英语规范打包为 Claude Code 插件、技能与 linter**

将航空航天维护文档用的受控语言规范 ASD-STE100（Issue 9）封装为多个形态：Claude Code Mod（/asd 命令、STE 面板、系统提示词规则）、可安装插件、agent 技能文件，以及独立 CLI linter。核心规则引擎检查句长、被动语态、动词形式、未批准词、拉丁缩写等（启发式实现，不含官方约 900 词词典）。提供 100% 严格模式与 Karpathy 80% 实用模式两种口径，产出 STE 版本改写、检查评分与会话记录。需要 Claude Code v2.1.287 及以上版本才能启用 mod 功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- /asd 命令切换 100% 严格模式与 80% 实用模式
- STE 面板将每条回答改写为维护手册格式的 ASD-STE100 文档
- lib/ste-engine.js 提供 8 类写作规则的启发式检查（无词性标注）
- 独立 CLI 可对文本文件做 lint 并格式化系统提示词

## 适用场景

- 让编码助手以 ASD-STE100 风格解释或重写技术逻辑
- 对技术文档做受控英语合规检查
- 把整个开发会话生成一份 STE 格式的会话记录

## 场景标签

`提示工程` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L23: This repository packages **ASD-STE100** into a complete ecosystem:
> L24: 1. **Claude Code Mod (`hooks/register.js`)**: An internal Claude Code extension that adds `/asd` commands, UI statu
> L27: 4. **Core Rule Engine & Linter (`lib/ste-engine.js`)**: Checks sentence and paragraph length, passive voice (with t

## 星数曲线

```mermaid
xychart-beta
    title "JAICHANGPARK/ASD-STE100 星数(近 17 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15"]
    y-axis "stars" 30 --> 58
    line [32, 35, 36, 38, 40, 43, 47, 48, 49, 50, 51, 52, 53, 54, 55, 56, 56]
```

2026-11-16 32 → 2026-12-15 56（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `45194cf48626` · [字段定义](../../DATASET.md)*
