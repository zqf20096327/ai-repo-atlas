# CLOUDWERX-DEV/skills-cli

⭐ 4 · Rust · MIT · 推送 2026-11-27 · [GitHub](https://github.com/CLOUDWERX-DEV/skills-cli) · [官网](https://cloudwerxlab.com) · 个人维护

**为 agent 技能库提供按需加载与管理的 Rust CLI**

单文件 Rust 二进制，将 agent 技能库保存在磁盘上，通过 search/load/ref/run 命令按需检索和加载，避免启动上下文携带全部技能目录。提供技能脚手架（new）、从 git 仓库或文件夹安装、格式校验、token 上限保护、pin/unpin 将技能链接为 agent 斜杠命令等功能；`skills skill` 输出内置指南供 agent 自学。需 Rust 1.85+ 构建或直接下载二进制。脚本以用户权限执行，README 提示安装前审查不可信来源的脚本。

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

- 按需渐进加载：search→load→单个 reference/脚本，token 上限防护
- 技能全生命周期管理：new/install/validate/remove
- pin 支持 7 个 agent 的斜杠命令链接
- 内置指南使 agent 一条命令学会使用本工具

## 适用场景

- 技能库过大导致 agent 启动上下文膨胀时按需加载
- 批量安装和校验来自 GitHub 仓库的技能
- 把常用技能固定为 agent 的斜杠命令

## 场景标签

 · 领域:LLM 基础设施/agent 工具链

## 证据(README 行号)

> L11: `skills` keeps your whole library of agent skills on disk and loads only the ones a task needs, when it needs them.
> L35: - **A real manager.** `new` scaffolds a valid skill, `install` takes skills from a git repo or a folder, `validate`

## 星数曲线

```mermaid
xychart-beta
    title "CLOUDWERX-DEV/skills-cli 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-11"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-05 3 → 2026-12-11 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `eb376831b8f5` · [字段定义](../../DATASET.md)*
