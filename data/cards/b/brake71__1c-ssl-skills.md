# brake71/1c-ssl-skills

⭐ 91 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/brake71/1c-ssl-skills) · 个人维护

**面向 1С:БСП 应用的 AI agent 技能包（Claude Code/Codex）**

为 AI agent 提供的 1С:БСП 3.1.11 技能包：以一个 umbrella 技能 `skills/bsp/` 组织，含按任务路由的 SKILL.md、24 个主题参考手册（场景、签名、示例、反模式）及基于 XML 配置导出校验方法/区域/行范围的 Python 脚本。提供 Linux/macOS shell 与 Windows PowerShell 安装脚本，支持指定 agent（Claude Code、Codex、OpenCode）与目标目录，支持从 Release 压缩包或 git clone 手动安装。技能针对 БСП 3.1.11，其他版本需按源码重新核对 API。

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

- 24 个主题参考手册含场景、方法签名、示例与反模式
- SKILL.md 仅 ASCII 字符，可在 legacy Windows 代码页环境安全读取
- bsp_api.py 按 XML 配置导出校验方法、区域与行范围
- 带 RED/GREEN 行为评测框架与冻结的参考矩阵

## 适用场景

- 在 1С:БСП 应用开发中让 agent 选用真实的公共模块与方法
- 区分稳定 API 与内部 API，避免编造接口
- 按配置导出核对方法签名与区域结构

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Скил для AI-агента, который помогает применять 1С:БСП 3.1.11 в прикладной
> L102: - `references/` — 24 тематических справочника со сценариями, сигнатурами,

## 星数曲线

```mermaid
xychart-beta
    title "brake71/1c-ssl-skills 星数(近 8 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-21", "2026-11-22", "2026-11-23", "2026-12-03", "2026-12-07"]
    y-axis "stars" 81 --> 92
    line [82, 85, 87, 88, 89, 90, 91, 91]
```

2026-11-07 82 → 2026-12-07 91（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `2155f1f2e8ad` · [字段定义](../../DATASET.md)*
