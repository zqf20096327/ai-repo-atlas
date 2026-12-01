# bardiakhosravi/tenets

⭐ 48 · JavaScript · MIT · 推送 2026-11-06 · [GitHub](https://github.com/bardiakhosravi/tenets) · [官网](https://www.npmjs.com/package/tenets) · 个人维护

**为 AI 编码代理安装 DDD/六边形架构护栏规则的工具**

Tenets 将版本化的架构规则安装到仓库本地，供 Claude Code、Cursor、Augment、GitHub Copilot 等 AI 编码代理在生成、架构评审与修复时读取同一套规则。通过 `npx tenets init` 检测仓库的代理、语言、框架并推荐集成，提供 scaffold、review-architecture、explain 等工作流命令；规则带稳定 ID，支持 core/pragmatic/strict 三档 profile。当前知识库面向 Python 后端服务，确定性源码分析与 CI 强制执行仍在计划中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一次编写规则，编译为 Claude Code/Cursor/Augment/Copilot 等各代理的专属视图
- 架构评审输出文件、严重度、规则 ID 与修复建议，可离线 `tenets explain` 查询
- core/pragmatic/strict 三档 profile 控制交付知识与评审可强制规则
- ownership 标记、--dry-run、diff 与 uninstall 仅移除自有文件

## 适用场景

- 让 AI 代理生成符合 DDD 边界与依赖方向的 Python 后端代码
- 对仓库某个限界上下文做架构评审并定位违规文件
- 企业内标准化多团队 AI 生成代码的架构基线

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L6: Tenets installs versioned, repository-local guidance for Claude Code, Cursor,
> L121: |Generate|Context-aware rules teach the agent how this repository expects domains, use cases, ports, adapters, tra
> L126: The current product enforces architecture through agent context and review

## 星数曲线

```mermaid
xychart-beta
    title "bardiakhosravi/tenets 星数(近 5 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-12-01"]
    y-axis "stars" 46 --> 49
    line [47, 48, 47, 48, 48]
```

2026-10-29 47 → 2026-12-01 48（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `5df796c6aac0` · [字段定义](../../DATASET.md)*
