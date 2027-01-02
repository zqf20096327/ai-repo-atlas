# borenchan/sdkmate

⭐ 218 · Rust · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/borenchan/sdkmate) · 个人维护 · 中文 README

**全栈开发者的 SDK 版本管理器，CLI+桌面端，可由 AI Agent 代管**

用 Rust 编写的跨平台 SDK 版本管理器，一条命令安装与切换 Java、Node.js、Python、Maven、Go、uv、bun、claude-code 等 40+ 开发工具，定位为替代 nvm/jenv/pyenv/sdkman 的统一方案。支持全局/项目/临时三种作用域的版本切换，进入项目目录自动切换、离开自动恢复。自带 Agent 技能文档，Claude Code、Codex 等编码助手读取后可代为执行安装与切换命令。提供 Homebrew、Scoop、一键脚本、手动下载等安装渠道，另有基于 GPUI 的原生桌面端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令管理 40+ 开发工具版本，全局/项目/临时三种作用域切换
- 项目目录自动切换版本、离开自动恢复（.sdkm.toml + shell hook）
- 自带 SKILL.md，Claude Code / Codex 等 Agent 可读取并代为调用 CLI
- 单一二进制约 4MB，可拷贝到 U 盘运行；另有 GPUI 原生桌面端

## 适用场景

- 在同一台机器上管理 Java/Node/Python/Go 等多语言 SDK 版本
- 进入不同项目目录时自动切换对应的 SDK 版本
- 让 Claude Code 等 AI 编码助手代为安装和切换开发环境

## 场景标签

 · 领域:开发者工具/版本管理

## 证据(README 行号)

> L22:  sdkmate (a.k.a. "时代楷模" 👀) is a pure-Rust , cross-platform SDK version manager with a native desktop app built on G
> L57:  🤖 AI Agent Friendly
> L70: - **🤖 AI-agent friendly, let AI manage your env**: ships with an agent skill doc — Claude Code / Codex / openclaw a

## 星数曲线

```mermaid
xychart-beta
    title "borenchan/sdkmate 星数(近 19 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 188 --> 220
    line [190, 192, 195, 196, 197, 199, 201, 203, 204, 206, 210, 211, 212, 213, 214, 215, 216, 218, 218]
```

2026-12-04 190 → 2027-01-02 218（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `38ce0a33ee71` · [字段定义](../../DATASET.md)*
