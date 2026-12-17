# bxmaximum/bitrix-framework-skills

⭐ 90 · PHP · MIT · 推送 2026-12-14 · [GitHub](https://github.com/bxmaximum/bitrix-framework-skills) · [官网](https://t.me/bxmaximum) · 个人维护

**为 AI 编码代理提供 1С-Битрикс D7 规范的技能集**

面向 Claude Code、Codex、Antigravity、Cursor 等 AI 编码代理的 1С-Битрикс 技能集，含 53 个技能，覆盖 ORM、控制器、缓存、安全、信息块、网店、Битрикс24 与服务器环境（BitrixEnv 9、Docker）。目的是让代理按 D7 规范而非旧式 API 编写代码；代理按任务自动打开对应技能。安装方式支持 npx skills 命令或打包为各代理的插件，另提供 AGENTS.md 与技能验证脚本。README 声明其非官方文档。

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

- 53 个技能按 SKILL.md 格式组织，含 rules/*.md 细分主题
- 提供 npx skills CLI 安装与多代理插件包（Claude Code/Codex/Antigravity/Cursor）
- 附 tools/verify-skills.php 脚本核对示例的 PHP 语法与 API 存在性
- 附带 Bitrix AI Challenge 基准评测项目链接

## 适用场景

- 让 AI 代理在 Bitrix 项目中按 D7 规范生成代码
- 为编码代理配置 ORM、安全、缓存等专题知识
- 选择性地安装网店或 Битрикс24 REST 相关技能

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Скиллы для Claude Code, Codex, Antigravity и Cursor (теперь Grok Build) помогают писать и проверять код на 1С-Битрик
> L7: Без подсказок нейросеть пишет для Битрикса старым API: `CIBlockElement::GetList`, `$DB->Query` со склейкой SQL, глоб
> L135: У каждого скилла вход `skills/<name>/SKILL.md`. В больших скиллах подробности лежат в `rules/*.md`, агент открывае

## 星数曲线

```mermaid
xychart-beta
    title "bxmaximum/bitrix-framework-skills 星数(近 18 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17"]
    y-axis "stars" 62 --> 92
    line [64, 65, 66, 67, 71, 72, 73, 75, 77, 81, 83, 84, 85, 87, 89, 88, 90, 90]
```

2026-11-18 64 → 2026-12-17 90（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `a4aa758a5694` · [字段定义](../../DATASET.md)*
