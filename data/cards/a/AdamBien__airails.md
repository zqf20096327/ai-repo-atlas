# AdamBien/airails

⭐ 81 · MIT · 推送 2026-12-21 · [GitHub](https://github.com/AdamBien/airails) · [官网](https://airails.dev) · 个人维护

**为 Java/Web 项目向 AI agent 安装开发规范技能包的向导**

提供一组 SKILLS.md 格式的开发规范与技能（Spec-Driven BCE、Java 25、MicroProfile、AWS CDK、无依赖静态 Web 等），并附带 airails 向导脚本将打包的技能按选定范围安装到 claude、copilot、codex、goose 等六个 agent 的全局或项目技能目录；技能按层级组合，低层决策由高层引用。安装器需 JDK 25+ 运行；也提供预打包 zip 与从源码克隆安装两条替代路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条 curl+java 命令安装技能包，全部参数可用 flag 传入以便 agent 与 CI 调用
- 支持 claude/vibe/kiro/copilot/codex/goose 六个 agent 的全局与项目目录
- 技能按语言/语义/架构/技术/风格/判定六层组合，bundle 之间可重叠安装
- 提供 source/python-to-java/java-distiller 等迁移与重构技能

## 适用场景

- 为团队统一 Java/Web 项目的 AI 编码规范
- 将遗留企业系统按迁移技能迁到现代 Java 栈
- 在 CI 中以 flag 方式安装指定 bundle

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: Home of Spec-Driven BCE (**sbce.space**) — development conventions, SKILLS.md, and AGENTS.md for building modern Jav
> L7: The `airails` wizard selects, downloads, and installs released skill bundles in one shot — globally into the home di

## 星数曲线

```mermaid
xychart-beta
    title "AdamBien/airails 星数(近 8 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-12-10", "2026-12-13", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 70 --> 82
    line [71, 72, 76, 77, 78, 80, 81, 81]
```

2026-11-23 71 → 2026-12-22 81（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `a621182f8146` · [字段定义](../../DATASET.md)*
