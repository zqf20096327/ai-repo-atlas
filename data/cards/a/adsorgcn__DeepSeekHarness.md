# adsorgcn/DeepSeekHarness

⭐ 25 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/adsorgcn/DeepSeekHarness) · [官网](https://dsh.ilang.guide/) · 组织维护 · 中文 README

**给 DeepSeek Harness 用户加持久记忆与一键安装的开源工具包**

iLang 开发、面向 DeepSeek Harness 用户的开源工具包（基于 iLang v5.0 与 Mem-Forever），提供四类功能：本地记忆体（每笔记忆一次 git 提交、哈希链防伪，只存本机）、四句式新手教程、按系统选择 bootstrap 脚本的一键安装，以及随包内置的技能库与多本工程书。通过向 Agent 粘贴一句话完成安装，默认本机模式、只从官方源装软件，支持 Windows/macOS/Linux，国内可走 Gitee/GitCode/CNB 镜像。在 DeepSeek Harness 0.2.2-rc.1 上验证，官方标注其为 Developer Preview，可能有破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地记忆体：窗口关闭后进度保留，每笔记忆对应一次 git 提交
- 一句话驱动的一键安装，Windows 用 bootstrap.ps1、macOS/Linux 用 bootstrap.sh
- 提供 MCP 服务器（5 个只读工具）供远程 MCP 客户端接入
- GitHub 推送自动同步到 Gitee/GitCode/腾讯 CNB 三处镜像

## 适用场景

- 为 DeepSeek Harness 配置跨窗口持久的本地记忆
- 新电脑上一句话完成 DSH 环境安装与配模型
- 接入技能市场与工程书做内容生产流程

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L12: iLang 开发、面向 DeepSeek Harness 用户的开源工具包，提供本地记忆、新手教程、一键安装和技能库。
> L28: 剩下它全包：装环境先问你再动手，放好全套，问几个问题认识你。Windows 走 bootstrap.ps1，macOS 与 Linux 走 bootstrap.sh，由 DSH 按系统选；软件只从官方源装；默认本机模式，什么都不上

## 星数曲线

```mermaid
xychart-beta
    title "adsorgcn/DeepSeekHarness 星数(近 9 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-14", "2026-12-20"]
    y-axis "stars" 17 --> 26
    line [18, 19, 20, 21, 22, 23, 24, 25, 25]
```

2026-11-21 18 → 2026-12-20 25（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `dd3eb2c70a06` · [字段定义](../../DATASET.md)*
