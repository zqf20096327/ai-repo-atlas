# xsko/elasticore-agent-kit

⭐ 3 · Shell · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/xsko/elasticore-agent-kit) · [官网](https://www.elasticore.io/docs/ai/agent-kit) · 个人维护

**让 AI 编码代理改 YAML 模型而非生成代码的 ElastiCORE 插件**

为基于 ElastiCORE（从 YAML 模型生成 Spring Boot 应用）的项目提供的插件，打包为 Claude Code 插件，并提供 opencode、Codex CLI、pi、oh-my-pi 安装脚本。机制包括：一份教代理读写 DSL 的 skill、在每次编辑和构建时运行的 hooks（拒绝对生成文件的编辑和 `-Pforce` 构建，DSL 变更后强制生成并编译）、modeler 与 reviewer 两个代理及四个命令。要求 JDK 17+ 与 ElastiCORE 3.0+；Windows 需 Git for Windows 以 bash 运行 hooks。附一次自测对比及基准说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- skill 提供 DSL 速查与三个完整 recipe（论坛/图书馆/商店）
- hooks 拒绝对生成文件的编辑与 -Pforce 构建，强制生成+编译后才允许结束
- modeler 代理把需求转为 DSL 变更并以业务语言汇报
- 同一安装打包支持 Claude Code、opencode、Codex CLI、pi、oh-my-pi

## 适用场景

- ElastiCORE 项目中让代理通过改 YAML 而非手写 Java 来变更功能
- 防止代理编辑会被构建覆盖的生成文件
- 为 ElastiCORE 本身贡献代码时切换到 contributor 模式的 hooks

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A Claude Code plugin for projects built with
> L11: silently stops following the YAML, and nobody notices. With this plugin the agent changes the YAML,
> L42: - **Hooks:** checks on every edit and build. An edit to a generated file is refused, with where the

## 星数曲线

```mermaid
xychart-beta
    title "xsko/elasticore-agent-kit 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-03"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-29 3 → 2026-12-03 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `c577f796f01f` · [字段定义](../../DATASET.md)*
