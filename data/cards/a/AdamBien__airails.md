# AdamBien/airails

⭐ 82 · MIT · 推送 2027-01-01 · [GitHub](https://github.com/AdamBien/airails) · [官网](https://airails.dev) · 个人维护

**为 Java 与 Web 项目安装 AI agent 编码技能包的向导**

以 curl 一行命令运行的单文件安装向导（需 JDK 25+），从 GitHub release 选择并安装技能包（bundle）到全局或项目目录；技能以 SKILLS.md/AGENTS.md 形式提供给 claude、copilot、codex、goose 等 6 种 agent。内容为 Spec-Driven BCE（SBCE）规范驱动工作流、Java 25/MicroProfile/AWS CDK/无依赖静态 Web 的编码约定，按六层（语言/语义/架构/技术/习惯/判定）组合。无 JDK 时可直接下载预打包 zip 解压。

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

- 向导支持全局与项目级安装，项目技能优先于同名全局技能
- 6 种 agent 目标目录与 per-agent 预打包 zip
- 技能按六层组合，下层约定在组合层沉默处生效
- bundle 清单：java-server/java-cli/web/migrations/fullstack/sbce 等

## 适用场景

- 为团队 agent 统一安装 Java 25 与 Web 编码约定技能
- 用 SBCE 规范驱动工作流分解能力并生成 EARS 测试
- 从克隆安装 main 分支技能以参与贡献

## 场景标签

`提示工程` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: Home of Spec-Driven BCE (**sbce.space**) — development conventions, SKILLS.md, and AGENTS.md for building modern Jav
> L7: The `airails` wizard selects, downloads, and installs released skill bundles in one shot — globally into the home di

## 星数曲线

```mermaid
xychart-beta
    title "AdamBien/airails 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-13", "2026-12-19", "2026-12-21", "2026-12-24", "2027-01-02"]
    y-axis "stars" 75 --> 83
    line [76, 77, 78, 80, 81, 82, 82]
```

2026-12-04 76 → 2027-01-02 82（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `7d05cd0043c3` · [字段定义](../../DATASET.md)*
