# bxmaximum/bitrix-framework-skills

⭐ 83 · PHP · MIT · 推送 2026-12-02 · [GitHub](https://github.com/bxmaximum/bitrix-framework-skills) · [官网](https://t.me/bxmaximum) · 组织维护

**给 1С-Битрикс 开发者的 AI 编码代理技能集**

由 BXMax 社区维护的 50 个技能（SKILL.md + rules 文件），安装到 Claude Code、Cursor、Codex 等代理中，使其按 1С-Битрикс D7 规范而非旧 API 编写代码。技能覆盖 ORM、控制器、缓存、安全、信息块、商店与 Битрикс24 REST/MCP 等主题，通过 npx skills CLI 一条命令安装到任意项目，代理按任务自动读取对应技能以避免填满上下文。PHP 示例经 php -l 与 verify-skills.php 脚本对照核心源码校验。非官方文档。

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

- 50 个技能覆盖 ORM/控制器/缓存/安全/商店/Битрикс24 等领域
- 一条 npx 命令安装到 ~60 种支持的代理，可选装单个技能
- PHP 示例经 php -l 与 verify-skills.php 对照核心源码校验
- 附官方 Битрикс24 REST 文档 MCP 服务器接入方式

## 适用场景

- 让 AI 代理在 Bitrix 项目中按 D7 规范生成代码
- 为 Claude Code/Cursor 配置 Bitrix 领域规则与 AGENTS.md
- 接入 MCP 服务器在代理中查询 Битрикс24 REST 文档

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Скиллы для Claude Code, Cursor и Codex, чтобы ИИ писал код на 1С-Битрикс по канону D7, а не legacy. 50 скиллов: ORM,
> L91: ## Каталог скиллов
> L93: Каждый скилл — `skills/<name>/SKILL.md`. Большие скиллы разбиты на темы в `rules/*.md`: агент читает только нужный 

## 星数曲线

```mermaid
xychart-beta
    title "bxmaximum/bitrix-framework-skills 星数(近 18 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 43 --> 86
    line [48, 46, 54, 56, 57, 59, 62, 64, 65, 66, 67, 71, 72, 73, 75, 77, 81, 83]
```

2026-11-02 48 → 2026-12-05 83（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `d27e4f10e94d` · [字段定义](../../DATASET.md)*
