# bxmaximum/bitrix-framework-skills

⭐ 84 · PHP · MIT · 推送 2026-12-02 · [GitHub](https://github.com/bxmaximum/bitrix-framework-skills) · [官网](https://t.me/bxmaximum)

**让 AI 编码代理按 1С-Битрикс D7 规范写代码的 51 个技能包**

由 BXMax 社区维护的 1С-Битрикс D7 技能集，供 Claude Code、Cursor、Codex 等 AI 编码代理加载。包含 51 个覆盖 ORM、控制器、缓存、安全、信息块、商城、Битрикс24 REST 等主题的技能，引导代理使用 D7 API 而非旧式写法（如 CIBlockElement::GetList、$DB->Query）。技能以 SKILL.md 与 rules/*.md 组织，通过 npx skills add 一条命令安装，代理按任务自行打开对应技能。提供 verify-skills.php 脚本核对 PHP 示例与内核源码，示例在 main 26.1100.0 上验证；附带 BXMax 的 Bitrix AI Challenge 基准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 51 个技能覆盖 D7 ORM、控制器、缓存、安全、信息块、商城与 Битрикс24
- 一条 npx 命令安装到 Claude Code/Cursor/Codex 等约 60 种代理
- verify-skills.php 脚本对内核源码核对类、方法与常量
- 可接入官方 Битрикс24 REST 文档 MCP 服务器

## 适用场景

- 让 AI 代理生成符合 D7 规范的 Битрикс 模块与组件代码
- 团队统一代理生成的 PHP 代码风格与安全实践
- 查阅 Битрикс24 REST 技能并接入文档 MCP 服务器

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L1: # Bitrix Framework Skills: скиллы для ИИ-агентов на 1С-Битрикс D7 и Битрикс24
> L3: Скиллы для Claude Code, Cursor и Codex помогают писать и проверять код на 1С-Битрикс D7. В наборе 51 скилл по ORM, к
> L7: Без подсказок нейросеть пишет для Битрикса старым API: `CIBlockElement::GetList`, `$DB->Query` со склейкой SQL, глоб

## 星数曲线

```mermaid
xychart-beta
    title "bxmaximum/bitrix-framework-skills 星数(近 19 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 43 --> 87
    line [46, 54, 56, 57, 59, 62, 64, 65, 66, 67, 71, 72, 73, 75, 77, 81, 83, 84, 84]
```

2026-11-07 46 → 2026-12-07 84（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `f2173d72ef6e` · [字段定义](../../DATASET.md)*
