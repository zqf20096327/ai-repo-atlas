# SimformSolutionsPvtLtd/flutter-ai-skills

⭐ 8 · MIT · 推送 2026-12-14 · [GitHub](https://github.com/SimformSolutionsPvtLtd/flutter-ai-skills) · 组织维护

**给 Flutter 开发者的 AI agent 技能集：升级与清理任务**

Simform 发布的开源 Flutter agent 技能与自定义 agent 仓库，逐个发布。含 flutter-upgrade（升级 Flutter/Dart 版本：依赖、各平台配置、废弃 API、构建与测试，改动前请求确认）与 flutter-unused-audit（检测未使用的 Dart 文件、代码、资源、包与 l10n 键并按置信度报告，批准后才删除）。技能以 SKILL.md+README.md 文件夹组织，通过 skills CLI 安装到支持 Agent Skills 的 agent，agents/ 目录条目不在该安装命令覆盖内。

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

- flutter-upgrade：覆盖依赖、Android/iOS/Web/macOS/Windows 配置与废弃 API 的版本升级流程
- flutter-unused-audit：带置信度级别的未使用资源审计，删除前需用户批准
- 通过 npx skills CLI 安装，支持一次安装全部技能并可指定多个 agent 目标

## 适用场景

- 把 Flutter 项目升级到新的 Flutter/Dart 版本
- 审计并清理项目中未使用的文件、资源与依赖包
- 为支持 Agent Skills 的 agent 配置 Flutter 开发技能

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: Open-source agent skills and custom agents for Flutter development, from Simform. We publish one at a time.
> L13: |`skills/`|Agent skills. Each skill is a folder with a `SKILL.md` and its own `README.md`.|

## 星数曲线

```mermaid
xychart-beta
    title "SimformSolutionsPvtLtd/flutter-ai-skills 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-25"]
    y-axis "stars" 2 --> 9
    line [3, 8, 8]
```

2026-12-16 3 → 2026-12-25 8（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `958b3f091091` · [字段定义](../../DATASET.md)*
