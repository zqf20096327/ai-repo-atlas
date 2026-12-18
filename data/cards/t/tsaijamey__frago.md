# tsaijamey/frago

⭐ 117 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/tsaijamey/frago) · [官网](https://github.com/tsaijamey/frago) · 个人维护 · 中文 README

**本地 Agent OS：驻留数字员工驱动机器与浏览器执行任务**

frago 在本机为 AI agent 提供运行环境：内置 CoreAgent 作为默认内核，用户可通过 hr 角色创建带岗位定义、数据文件夹与台账的驻留数字员工；同一岗位可改绑 Claude Code、Codex、OpenCode、Antigravity 等内核。提供签名浏览器控制（CDP）与后台桌面、跨角色任务交接与并行克隆、决策卡片与零 token recipe、定时与远程控制等子系统。安装脚本装好 CLI 与本地服务（端口 8093 的 Web cockpit），也支持 uv 手动安装或 Claude Code 插件方式。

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

- 内置 CoreAgent 直接运行在用户自己的 API key 上，不锁定厂商
- 数字员工机制：岗位定义、数据文件夹、台账与跨角色交接（invoke/ask/clone）
- 内核可替换：同一岗位可绑定 Claude Code、Codex、OpenCode、Antigravity
- 签名浏览器标签分组与脚本化后台桌面控制

## 适用场景

- 雇佣研究/开发/助理角色让 AI 在本机持续处理任务
- 驱动已登录的浏览器完成自动化操作
- 多个 agent 角色并行分工并传递工作成果

## 场景标签

`浏览器自动化` `编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: **The Agent OS that runs on your computer, with a resident team of digital employees.**
> L64: frago owns the control plane on your machine: roles, memory, workspaces, rules, and the decision loop.
> L78: A post defines duties, data folder, knowledge domains, and recipes. The kernel is a binding you can change at any t

## 星数曲线

```mermaid
xychart-beta
    title "tsaijamey/frago 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-12-03", "2026-12-05", "2026-12-12", "2026-12-18"]
    y-axis "stars" 112 --> 118
    line [113, 114, 115, 116, 117, 117]
```

2026-11-19 113 → 2026-12-18 117（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `1b714535c14c` · [字段定义](../../DATASET.md)*
