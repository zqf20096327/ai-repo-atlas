# brake71/1c-ssl-skills

⭐ 97 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/brake71/1c-ssl-skills) · 个人维护

**面向 1C 应用开发者的 BSP 标准库 AI agent 技能包**

为一个 AI agent skill 包：帮助在 1C 应用开发中正确使用标准子系统的库（版本 3.1.11），内容包括一个 umbrella skill（含 SKILL.md 路由与 33 个专题参考手册）和一个用于按 XML 配置导出校验方法与区域的 Python 脚本。安装脚本支持 Claude Code、Codex、OpenCode 等多种 agent 目录布局，支持 Linux/macOS 与 Windows 的安装方式，也可手动复制或 git clone。项目附带基于 Pi CLI 的 RED/GREEN 行为评测框架与覆盖矩阵。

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

- 33 个专题参考手册覆盖 64/70 个 BSP 子系统的使用场景
- bsp_api.py 脚本可对配置导出校验方法、模块与行区间
- 支持 Claude Code、Codex、OpenCode 等多个 agent 的安装路径
- 内置 Pi CLI 驱动的 RED/GREEN 行为评测与 reference 覆盖矩阵

## 适用场景

- 在 1C:Enterprise 项目开发中让 agent 按 BSP 规范选择公共模块与 API
- 区分 BSP 稳定 API 与内部 API，避免 agent 编造接口
- 对配置导出运行脚本校验方法签名与区域
- 为 BSP skill 的行为回归构建评测门禁

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Скил для AI-агента, который помогает применять 1С:БСП 3.1.11 в прикладной
> L100: - `SKILL.md` — маршрутизатор по задачам в UTF-8;
> L101: - `references/` — 33 тематических справочника со сценариями, сигнатурами,

## 星数曲线

```mermaid
xychart-beta
    title "brake71/1c-ssl-skills 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 89 --> 98
    line [90, 91, 92, 93, 94, 95, 96, 97, 97]
```

2026-12-02 90 → 2026-12-31 97（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `8a7d72468403` · [字段定义](../../DATASET.md)*
