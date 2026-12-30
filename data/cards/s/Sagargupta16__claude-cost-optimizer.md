# Sagargupta16/claude-cost-optimizer

⭐ 55 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Sagargupta16/claude-cost-optimizer) · [官网](https://sagargupta.online/claude-cost-optimizer/) · 个人维护

**为 Claude Code 用户评分配置并统计近 30 天用量成本的工具集**

一组围绕 Claude Code 的成本工具：claude-rate 用单个 stdlib Python 脚本本地读取项目与 ~/.claude，按 7 类评分（A+ 到 F）并统计近 30 天 token 花费、缓存命中率与可执行的修复命令；cost-mode 是可安装的 skill，通过精简输出、建议便宜模型与 CLI 工具来降低 token 消耗；另有基于 Anthropic 定价、感知缓存的费用计算器、Repo Analyzer/Badge Checker 等 GitHub Pages 网页工具、MCP cost server 与 VS Code 扩展。脚本流式运行无需安装与注册，数据不离开本机，需 Python 3.10+。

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

- claude-rate 单命令评分项目与用户配置并输出 --fix 修复命令
- --usage 统计近 30 天花费、缓存命中、按会话/项目拆分与 --what-if 换模型重定价
- cost-mode skill 提供三档输出精简模式并建议 /model haiku 等省钱操作
- 网页版 Repo Analyzer / Cost Calculator / Badge Checker 全在浏览器运行

## 适用场景

- 评估我的 Claude Code 配置并拿到可复制的优化命令
- 统计我最近 30 天各模型的 token 花费与缓存命中情况
- 为仓库加一个成本评分的 shields.io 徽章
- CI 中在评分低于 B 或常驻指令超预算时失败构建

## 场景标签

 · 领域:LLM 基础设施/成本工具

## 证据(README 行号)

> L11: **One command grades your Claude Code setup, prices your last 30 days of usage, and prints the fixes.** Nothing to 
> L124:  How the toolkit fits together, in three rows. Top row, what the tools read: any public repo, your repo (CLAUDE.md

## 星数曲线

```mermaid
xychart-beta
    title "Sagargupta16/claude-cost-optimizer 星数(近 10 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-14", "2026-12-25", "2026-12-26", "2026-12-30"]
    y-axis "stars" 46 --> 56
    line [47, 48, 49, 50, 51, 52, 53, 54, 55, 55]
```

2026-12-01 47 → 2026-12-30 55（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `cf1be06c64e8` · [字段定义](../../DATASET.md)*
