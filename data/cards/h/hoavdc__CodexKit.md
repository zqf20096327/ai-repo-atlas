# hoavdc/CodexKit

⭐ 27 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/hoavdc/CodexKit) · [官网](https://codexkit.pages.dev/) · 个人维护 · 中文 README

**给 Codex 用户的 90 个办公技能与模板入门套件**

面向 Codex 的入门仓库，包含 90 个可安装技能（分 14 个插件组）、playbook 提示词、14 个自动化任务配方、18 个模板、9 个部门工作区套件与技能查找索引。技能通过脚本安装到 $HOME/.agents/skills 或仓库内 .agents/skills，采用 5 层技能框架（意图/知识/执行/验证/演化）与三级结构。非技术用户可通过 release 压缩包与 Windows 双击脚本安装；另提供导出为 ChatGPT Work 插件包的构建命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 90 个可安装 Codex Skills，分 14 个插件组与 8 个类别
- 5 层技能框架（Intent/Knowledge/Execution/Verification/Evolution）与三级覆盖
- 跨平台安装脚本与 Windows 双击安装包，支持用户级或仓库级安装位置
- 可导出为 ChatGPT Work 插件 ZIP 包

## 适用场景

- 会议纪要转为任务分工表、跟进邮件与周报
- 为团队沉淀可复用的提示词、审查标准与部门模板
- 按情景通过技能索引查找并安装对应技能
- 将敏感工作流技能设为显式调用以避免误激活

## 场景标签

`提示工程` `工作流自动化` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L54: - `skills/`: 90 installable Codex Skills across 14 plugin groups — engineering, high-reasoning business work, and l
> L107: By default, both scripts copy every folder from `skills/` into `$HOME/.agents/skills`, which matches the user-scop

## 星数曲线

```mermaid
xychart-beta
    title "hoavdc/CodexKit 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-11-26 27 → 2026-12-25 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `54f7e092c080` · [字段定义](../../DATASET.md)*
