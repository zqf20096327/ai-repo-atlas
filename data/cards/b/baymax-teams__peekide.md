# baymax-teams/peekide

⭐ 24 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/baymax-teams/peekide) · 组织维护 · 中文 README

**为审查 AI 写的代码提供的轻量 IDE，看改动、跑服务、断点调试**

一个跨 Windows/macOS/Linux 的轻量 IDE，定位是查看与把关 AI 生成的代码：提供提交图、逐行 Blame、并排差异、三方合并、交互式变基等 Git 功能，以及多语言运行配置与断点调试（Java/Node.js/Python/Go/Rust）、轻量编辑器与内置终端。AI 相关机制包括：AI 审查轮次（记录 AI 改动并支持按行批注交还）、可选本机 MCP 服务供 Claude Code 等客户端调用其运行配置与改动查看（默认关闭）。安装包无代码签名（Windows 需手动放行）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 提交图、逐行追溯、并排对比、三方合并、交互式变基等 Git 审查能力
- Java/Node.js/Python/Go/Rust 断点调试与运行配置，可从 .idea/.vscode/.claude 导入
- AI 审查轮次：标记 AI 改动，按行写意见一次交还
- 可选本机 MCP 服务让 Claude Code 等客户端启动配置、读输出、领审查意见（默认关闭）

## 适用场景

- AI 写完代码后快速审查改动再提交
- 不用打开大型 IDE 就能跑服务和断点调试
- 把已有的 IDEA/PyCharm 项目带 SDK 和运行配置迁移过来查看
- 让 Claude Code 通过 MCP 调用本地运行配置并读取审查意见

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3:  AI 负责写，你负责看一眼。
> L47: - **AI 审查**：让 AI 动手前开始一轮，之后它改过什么一目了然，提交过的也算；在某一行写下意见，一次交还给它
> L50: - **给 AI 用**：可选的本机 MCP 服务，让 Claude Code 等客户端启动你保存的配置、读取输出、查看改动、领取你的审查意见、搜索代码。默认关闭

## 星数曲线

```mermaid
xychart-beta
    title "baymax-teams/peekide 星数(近 3 点)"
    x-axis ["2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 22 --> 25
    line [23, 24, 24]
```

2026-12-30 23 → 2027-01-02 24（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `5036cb104189` · [字段定义](../../DATASET.md)*
