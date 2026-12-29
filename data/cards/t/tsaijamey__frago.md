# tsaijamey/frago

⭐ 117 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/tsaijamey/frago) · [官网](https://github.com/tsaijamey/frago) · 个人维护 · 中文 README

**在本地为 AI Agent 提供持久运行环境的自动化系统**

frago 定位为运行在用户计算机上的 Agent 基础设施：为 AI 代理提供持久化的角色（数字员工）、数据文件夹、台账与规则，支持通过 CDP 控制已登录浏览器和后台桌面。内置 CoreAgent 直接使用用户自己的 API key，同一岗位可绑定 Claude Code、Codex、OpenCode 等不同内核，员工间可通过命令交接或并行执行任务。通过脚本安装器或 uv（Python 3.13+）安装，提供 CLI 与本地 Web 控制台（127.0.0.1:8093）。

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

- 内置 CoreAgent 直接运行于用户自有 API key，不锁定供应商
- 同一岗位可绑定 Claude Code/Codex/OpenCode/Antigravity 等内核
- 数字员工持久化：数据文件夹、台账与规则跨会话保留
- 原生 CDP 控制已登录浏览器及后台桌面，支持定时任务与远程配对

## 适用场景

- 让常驻 AI 员工持续管理研究、开发等日常任务
- 自动化操作已登录的浏览器页面和后台桌面
- 多个 Agent 角色之间交接工作或并行执行任务

## 场景标签

`浏览器自动化` `编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: frago gives AI agents a computer to work on. Hire digital employees (researcher, developer, assistant), each with a 
> L78: A post defines duties, data folder, knowledge domains, and recipes. The kernel is a binding you can change at any t
> L104: |**Signed-in browser and background desktop**|Color-coded tab groups in your signed-in browser; a scriptable backg

## 星数曲线

```mermaid
xychart-beta
    title "tsaijamey/frago 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-05", "2026-12-12", "2026-12-29"]
    y-axis "stars" 113 --> 118
    line [114, 115, 116, 117, 117]
```

2026-11-30 114 → 2026-12-29 117（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `e4c0422343ef` · [字段定义](../../DATASET.md)*
