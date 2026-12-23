# AdamBien/airails

⭐ 81 · MIT · 推送 2026-12-22 · [GitHub](https://github.com/AdamBien/airails) · [官网](https://airails.dev) · 个人维护

**为 AI agent 安装 Java/Web 开发约定技能包的安装向导**

airails 是一个技能安装器：从发布渠道一次性选择、下载并安装面向 AI 编码 agent 的技能包（SKILLS.md/AGENTS.md 约定），支持全局或项目级安装，覆盖 Java 25 CLI、MicroProfile 服务器、AWS CDK、静态 Web 开发及遗留系统迁移等场景。技能按六层组合（语言/语义/架构/技术/惯用/验收），支持 claude、copilot、codex 等六种 agent 的技能目录。需 JDK 25+；无 JDK 时可下载预打包 zip 直接解压。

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

- 单命令向导安装技能包，全局或项目级，支持 CI 以参数方式运行
- 支持 claude/vibe/kiro/copilot/codex/goose 六种 agent 的技能目录
- 六层技能组合机制：低层决策固定，上层复用不重复决策
- 提供 java-cli/microprofile/aws-cdk/web/migrations 等多个 bundle

## 适用场景

- 为我的编码 agent 配置一套 Java/Web 开发约定技能
- 项目内签入技能约定，团队统一 agent 行为
- 用迁移类技能把遗留 Python/Java 代码转成现代 Java CLI

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L7: The `airails` wizard selects, downloads, and installs released skill bundles in one shot — globally into the home di
> L33: Bundles are agent-neutral subsets, one zip per bundle in the rolling skills release. The stack bundles share a core
> L90: AI agents installing the skills themselves should follow AGENTS.md.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `10187abce142` · [字段定义](../../DATASET.md)*
