# jeremylongshore/tons-of-skills-marketplace

⭐ 2,989 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/jeremylongshore/tons-of-skills-marketplace) · [官网](https://tonsofskills.com) · 组织维护

**面向 Claude Code 等用户分发 agent 技能的模型无关市场**

由 Intent Solutions 运营的 agent 技能市场，提供 429 个目录插件、2,721 个技能，按 19 个类别组织。核心机制为四层构件分类（canonical skill/generated adapter/first-party package/upstream mirror），canonical 层不带 harness，Claude Code 为已验证的本地 harness，外部插件默认镜像托管并在内容锁文件中记录上游来源与许可证。通过 ccpi CLI 或 Claude Code 内命令安装，npm 命名空间含 378 个包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 2,721 个市场可见技能，19 个类别，429 个目录插件
- 四类构件区分与上游来源镜像溯源（content lockfile 固定 commit）
- ccpi CLI 与 Claude Code marketplace 命令两种安装方式
- 认证分级（T0–T4）已定义但尚未发放任何认证

## 适用场景

- 为 Claude Code agent 查找并安装技能插件包
- 按类别浏览 DevOps、安全、MCP server 等领域的现成技能
- 将外部技能仓库以镜像方式纳入统一目录并保留上游署名

## 场景标签

`编码 Agent` `精选清单` · 领域:编码与开发

## 证据(README 行号)

> L7: **A model-agnostic agent-skills platform.** The canonical layer is harness-free by construction; Claude Code is curr
> L27: /plugin marketplace add jeremylongshore/claude-code-plugins
> L33: pnpm add -g @intentsolutionsio/ccpi

## 星数曲线

```mermaid
xychart-beta
    title "jeremylongshore/tons-of-skills-marketplace 星数(近 22 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 2911 --> 2997
    line [2918, 2922, 2924, 2925, 2926, 2932, 2935, 2941, 2945, 2948, 2952, 2953, 2957, 2959, 2964, 2965, 2971, 2974, 2976, 2980, 2989, 2990]
```

2026-11-13 2,918 → 2026-12-12 2,990（+72）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `026cdaef1de6` · [字段定义](../../DATASET.md)*
