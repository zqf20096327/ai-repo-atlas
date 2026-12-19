# adsorgcn/DeepSeekHarness

⭐ 25 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/adsorgcn/DeepSeekHarness) · [官网](https://dsh.ilang.guide/) · 组织维护 · 中文 README

**给 DeepSeek Harness 用户提供记忆、教程、一键安装与技能库的工具包**

面向 DeepSeek Harness（DSH）用户的工具包，由 iLang 开发，基于 iLang 与 Mem-Forever。核心机制：记忆体把用户习惯与进度写成纯文本本地文件，每笔记忆对应一次 git 提交并用哈希链防伪；安装方式是向 DSH 创造模式粘贴一句引导语，由 Agent 读取安装说明并按用户确认执行，Windows 走 bootstrap.ps1，macOS/Linux 走 bootstrap.sh；附新手教程、一键安装与内置技能库。仅在 DeepSeek Harness 0.2.2-rc.1 上验证，DSH 处于 Developer Preview，官方提示可能有破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 持久本地记忆：每笔记忆一次 git 提交，哈希链防伪，可备份到私有仓库
- 一句话安装：贴引导语由本地 Agent 按确认执行，软件只从官方源装
- 内置技能库与工程书（自媒体、出片、SEO 体检、论文链等）
- 提供 MCP 只读接入：5 个工具、28 项固定公开资源，无需账号或 API Key

## 适用场景

- 新电脑上让 DSH 一句话装齐环境并完成模型配置
- 跨窗口/换机延续上次任务进度与个人规矩
- 新手按四句话教程完成读文档、启动、配模型、写人格
- 在支持远程 MCP 的客户端中查询安装指引与技能市场

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L12: iLang 开发、面向 DeepSeek Harness 用户的开源工具包，提供本地记忆、新手教程、一键安装和技能库。
> L28: 剩下它全包：装环境先问你再动手，放好全套，问几个问题认识你。Windows 走 bootstrap.ps1，macOS 与 Linux 走 bootstrap.sh，由 DSH 按系统选；软件只从官方源装；默认本机模式，什么都不上
> L42: **新手教程** · 第一句，先学 iLang。教程不教你用 DSH：第一句让它去读 iLang 运行文件，读完用三句话告诉你学到了什么；第二句让它把你跑起来；第三句配模型，新手默认 deepseek-flash；第四句把灵魂写进

## 星数曲线

```mermaid
xychart-beta
    title "adsorgcn/DeepSeekHarness 星数(近 10 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-14", "2026-12-19"]
    y-axis "stars" 16 --> 26
    line [17, 18, 19, 20, 21, 22, 23, 24, 25, 25]
```

2026-11-20 17 → 2026-12-19 25（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9599e14f7db6` · [字段定义](../../DATASET.md)*
