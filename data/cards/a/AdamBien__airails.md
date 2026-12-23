# AdamBien/airails

⭐ 81 · MIT · 推送 2026-12-22 · [GitHub](https://github.com/AdamBien/airails) · [官网](https://airails.dev) · 个人维护

**为编码 agent 安装 Java/Web 开发规范技能包的工具**

提供面向 Java 与 Web 开发的 AI agent 技能集合与安装向导：按 java-server、java-cli、web、migrations、fullstack、sbce 等 bundle 组织 SKILLS.md 规范，支持一键安装到 claude、vibe、kiro、copilot、codex、goose 六种 agent 的全局或项目 skills 目录，项目技能优先于同名全局技能。安装器需 JDK 25+，也可无 JDK 直接下载预打包 zip 解压；支持从源码克隆安装及技能列表/删除管理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 向导式一键安装技能 bundle 到 6 种 agent 的 skills 目录，支持 CI 用的全 flag 非交互模式
- 6 层技能组合机制（语言/语义/架构/技术/惯用/判断），低层为高层提供固定决策
- SBCE 规格驱动工作流：capability spec 与业务组件一一对应，代码向规格收敛
- 含 java-distiller、python-to-java 等既有代码转换与迁移技能

## 适用场景

- 为 Claude/Copilot 等 agent 配置团队 Java 编码规范
- 用规格驱动流程开发 MicroProfile 后端或静态 Web 项目
- 将遗留系统迁移到现代 Java 25 技术栈
- 将 Python 脚本转换为零依赖 Java CLI 程序

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Home of Spec-Driven BCE (**sbce.space**) — development conventions, SKILLS.md, and AGENTS.md for building modern Jav
> L7: The `airails` wizard selects, downloads, and installs released skill bundles in one shot — globally into the home di

## 星数曲线

```mermaid
xychart-beta
    title "AdamBien/airails 星数(近 8 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-12-10", "2026-12-13", "2026-12-19", "2026-12-21", "2026-12-23"]
    y-axis "stars" 70 --> 82
    line [71, 72, 76, 77, 78, 80, 81, 81]
```

2026-11-24 71 → 2026-12-23 81（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `eed9e38a8794` · [字段定义](../../DATASET.md)*
