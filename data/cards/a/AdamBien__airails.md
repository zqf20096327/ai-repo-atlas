# AdamBien/airails

⭐ 82 · MIT · 推送 2026-12-30 · [GitHub](https://github.com/AdamBien/airails) · [官网](https://airails.dev) · 个人维护

**为 Java/Web 项目安装 AI 编码代理技能包的向导工具**

airails 提供基于规范的 Java 25 与 Web 开发约定，以 SKILLS.md 形式打包为技能集（BCE 架构、SBCE 规范驱动流程、持久化、AWS CDK、静态 Web 等），并通过向导脚本一键安装到 claude/vibe/kiro/copilot/codex/goose 六个编码代理的全局或项目技能目录。支持按 bundle 组合安装、克隆仓库安装、免 JDK 的 zip 解压安装，技能按六层组合且项目级技能优先于全局。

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

- 向导脚本一条命令安装技能包到 6 种编码代理的技能目录
- 技能按语言、语义、架构、技术、惯用、判定六层组合
- 提供 java-server/java-cli/web/fullstack 等多个 bundle
- 支持 curl 脚本、git clone、zip 解压三种安装途径

## 适用场景

- 为 Claude Code 等 AI 编码代理配置 Java 项目规范
- 让代理按 SBCE 规范驱动流程分解能力并收敛代码
- 迁移遗留企业系统到现代 Java/Web 技术栈

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: The `airails` wizard selects, downloads, and installs released skill bundles in one shot — globally into the home di
> L18: `-list` lists the released bundles, `-help` the options; values take either form, `-project .` or `-project:.`. The
> L20: |Agent|Global|Project-local|

## 星数曲线

```mermaid
xychart-beta
    title "AdamBien/airails 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-13", "2026-12-19", "2026-12-21", "2026-12-24", "2026-12-31"]
    y-axis "stars" 75 --> 83
    line [76, 77, 78, 80, 81, 82, 82]
```

2026-12-02 76 → 2026-12-31 82（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `cfe55c7155b5` · [字段定义](../../DATASET.md)*
