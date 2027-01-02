# adsorgcn/DeepSeekHarness

⭐ 26 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/adsorgcn/DeepSeekHarness) · [官网](https://dsh.ilang.guide/) · 组织维护 · 中文 README

**DeepSeek Harness 用户的本地记忆、安装与技能工具包**

iLang 开发、面向 DeepSeek Harness 用户的开源工具包，围绕四块功能：本地记忆体（每笔记忆为一次 git 提交，哈希链防伪，支持备份到私有仓库）、四句话新手教程（含模型配置）、一键安装（bootstrap.ps1/.sh，只走官方源，每步确认）、技能库与工程书市场。接入方式包括向 Agent 粘贴安装指令、MCP 远程接入（5 个只读工具、28 项公开资源）与 WebMCP。默认本机模式，出网仅限模型 API 请求与用户配置的备份。已在 DeepSeek Harness 0.2.2-rc.1 上验证，官方标注该版本仍为 Developer Preview，可能有破坏性变更。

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

- 本地记忆体：每笔记忆对应一次 git 提交，哈希链防伪，可备份到私有仓库
- 一键安装脚本（Windows bootstrap.ps1 / macOS、Linux bootstrap.sh），只走官方源并逐步确认
- MCP 远程接入：5 个只读工具（概览、安装指引、文档检索、读取、技能市场查询），无需账号或 API Key
- 国内镜像：Gitee/GitCode/腾讯 CNB 与 GitHub 同步

## 适用场景

- 给 DeepSeek Harness 配置跨窗口持久的本地记忆
- 新电脑上一句话装齐环境与可选工具
- 通过技能市场获取工程书与官方插件
- 微信、QQ 分享场景下使用国内镜像的指导站地址

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L13: iLang 开发、面向 DeepSeek Harness 用户的开源工具包，提供本地记忆、新手教程、一键安装和技能库。
> L43: **新手教程** · 第一句，先学 iLang。教程不教你用 DSH：第一句让它去读 iLang 运行文件，读完用三句话告诉你学到了什么；第二句让它把你跑起来；第三句配模型，新手默认 deepseek-flash；第四句把灵魂写进
> L98: **Agent Ready 100/100 · Level 5 Agent-Native** — 2026-11-18 默认 All Checks 实测。查看完整结果 ↗

## 星数曲线

```mermaid
xychart-beta
    title "adsorgcn/DeepSeekHarness 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-14", "2026-12-27", "2027-01-02"]
    y-axis "stars" 21 --> 27
    line [22, 23, 24, 25, 26, 26]
```

2026-12-04 22 → 2027-01-02 26（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `15ce784e1e8c` · [字段定义](../../DATASET.md)*
