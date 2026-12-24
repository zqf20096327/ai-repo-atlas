# borenchan/sdkmate

⭐ 213 · Rust · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/borenchan/sdkmate) · 个人维护 · 中文 README

**给全栈开发者的多 SDK 版本管理器，支持 AI Agent 调用**

纯 Rust 编写的跨平台 SDK 版本管理器，一条命令安装和切换 Java、Node.js、Python、Maven、Go 等 40+ 开发工具；支持全局、项目（.sdkm.toml + shell hook 自动切换/恢复）、临时三种作用域，切换失败自动回滚，单二进制约 4MB 可便携运行。提供基于 GPUI 的原生桌面端与同一 Rust 核心的 CLI。附带 Agent Skill 文档，供 Claude Code、Codex 等 AI 编码助手读取后直接调用命令管理环境；Windows 原生支持，init/switch 需管理员终端写注册表与符号链接。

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

- 一条命令管理 40+ 工具的安装与版本切换，替代多个单语言版本管理器
- 全局/项目/临时三种切换作用域，进入项目目录自动切换、离开自动恢复
- 附带 Agent Skill 文档，Claude Code/Codex 等助手可读取后直接调用
- 失败自动回滚 + 原子写配置，操作步骤逐步打印

## 适用场景

- 在同一台机器上管理 Java、Node、Python 等多语言 SDK 版本
- 进入不同项目目录时自动切换对应 SDK 版本
- 让 AI 编码助手代替人工安装和切换开发环境
- 从 U 盘或任意路径便携运行开发环境管理工具

## 场景标签

 · 领域:开发者工具/环境管理

## 证据(README 行号)

> L22:  sdkmate (a.k.a. "时代楷模" 👀) is a pure-Rust , cross-platform SDK version manager with a native desktop app built on G
> L70: - **🤖 AI-agent friendly, let AI manage your env**: ships with an agent skill doc — Claude Code / Codex / openclaw a
> L119: All channels install the **desktop edition (CLI + GUI)** by default; a CLI-only variant is available everywhere fo

## 星数曲线

```mermaid
xychart-beta
    title "borenchan/sdkmate 星数(近 21 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 170 --> 215
    line [173, 177, 178, 181, 184, 186, 189, 190, 192, 195, 196, 197, 199, 201, 203, 204, 206, 210, 211, 212, 212]
```

2026-11-25 173 → 2026-12-24 212（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `3098db4b42e1` · [字段定义](../../DATASET.md)*
