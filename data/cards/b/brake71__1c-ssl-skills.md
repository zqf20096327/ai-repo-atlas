# brake71/1c-ssl-skills

⭐ 95 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/brake71/1c-ssl-skills) · 个人维护

**面向 1C 开发者的 AI agent БСП 标准库技能包**

供 AI agent 使用的单一伞形技能（skills/bsp），用于在 1C:БСП 3.1.11 应用开发中选取真实的公共模块与方法、区分稳定 API 与内部 API。内容由英文路由 SKILL.md、30 个俄语主题参考手册及基于 XML 导出校验方法/区域的 Python 脚本组成。提供 shell 与 PowerShell 安装脚本，支持 Claude Code、Codex、OpenCode 等目录，可指定 git ref，也可从 Release 压缩包或 git clone 手动复制。参考内容针对 БСП 3.1.11，其他版本需自行核对签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 30 个主题参考手册，覆盖场景、签名、示例与反模式
- bsp_api.py 脚本按 XML 配置导出校验方法、区域与行范围
- 支持 Claude Code/Codex/OpenCode 多 agent 目录安装与 --ref 版本指定
- 附带 38+15 场景的行为评估语料与 RED/GREEN 测试框架

## 适用场景

- 在 1C:БСП 项目中让 agent 按标准库规范选择公共模块与方法
- 避免 agent 编造不存在的 БСП 接口
- 按 XML 导出核对方法签名与稳定 API

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Скил для AI-агента, который помогает применять 1С:БСП 3.1.11 в прикладной
> L100: - `SKILL.md` — ASCII-only маршрутизатор по задачам: первое чтение безопасно
> L102: - `references/` — 30 тематических справочников со сценариями, сигнатурами,

## 星数曲线

```mermaid
xychart-beta
    title "brake71/1c-ssl-skills 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-12-03", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22"]
    y-axis "stars" 89 --> 96
    line [90, 91, 92, 93, 94, 95]
```

2026-11-23 90 → 2026-12-22 95（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `f11310236cdf` · [字段定义](../../DATASET.md)*
