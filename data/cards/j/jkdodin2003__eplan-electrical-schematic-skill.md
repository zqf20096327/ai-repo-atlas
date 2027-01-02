# jkdodin2003/eplan-electrical-schematic-skill

⭐ 56 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/jkdodin2003/eplan-electrical-schematic-skill) · 个人维护 · 中文 README

**让 AI Agent 按专业标准生成与改造 EPLAN 电气图纸的技能包**

面向 Claude Code / Codex / Cursor / DeepSeek Harness 等 Agent 的 EPLAN Electric P8 技能配置：内置覆盖 2.7–2.9 与 2022–2027 的自动探测编译链（build.ps1）、库源强制与探库脚本、老图改造防返工手册、标题栏与 PDF 元数据防污染工具，以及 5 重验收门禁（校验自修复、网表闭环、视觉审计、独立还原、页清单/跳转门禁）。部署支持 Agent 自动部署、skills CLI（npx）与手动 PowerShell 克隆三种方式；默认不装本地 MCP，依赖本机已安装 EPLAN 与 .NET 运行时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨 EPLAN 2.7–2.9 与 2022–2027 的自动探测编译链与条件编译适配
- 元器件严禁散线手绘，强制官方符号库/宏库与 Data Portal 原厂库源
- 老图改造防返工体系：基线快照、网表指纹、校验码基数与增量断言
- 5 重验收门禁含 180 DPI 渲染审计与器件级 PDF 跳转坐标门禁

## 适用场景

- 用 AI Agent 从零生成符合 IEC/GB 标准的 EPLAN 电气工程
- 改造客户已有 EPLAN 老图且不引入新的校验错误
- 交付前对图纸做碰撞、元数据与页清单自动核验

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L6: > 让 DeepSeek Harness / Claude Code / Codex / Antigravity / Cursor 稳定产出「**IEC/GB 标准、官方库/官网原厂元器件（严禁散线手绘）、原生网表闭环、出版级零碰撞
> L25: **本 Skill (v2.2.0) 把两代 EPLAN（2.9 SP1 与 2022–2027）的一线实战避坑经验与自动化门禁全部固化为可执行脚本与硬规范**，让 AI 少踩坑、少返工、真正按专业电气工程师标准交活。
> L54: - **1. 2.7–2.9 与 2022–2027 全版本原生编译链（非脆弱 GUI 点击）**

## 星数曲线

```mermaid
xychart-beta
    title "jkdodin2003/eplan-electrical-schematic-skill 星数(近 6 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 39 --> 57
    line [40, 46, 52, 55, 56, 56]
```

2026-12-27 40 → 2027-01-02 56（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `5aa041f3c6b9` · [字段定义](../../DATASET.md)*
