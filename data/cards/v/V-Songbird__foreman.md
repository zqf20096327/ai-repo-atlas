# V-Songbird/foreman

⭐ 36 · JavaScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/V-Songbird/foreman) · [官网](https://github.com/V-Songbird/foundry) · 个人维护

**为 Claude Code/Codex 提供跨会话项目路线图记忆的插件**

Foreman 是面向 AI 编码助手（Claude Code、Codex、Antigravity）的附加组件：把散落的任务整理成路线图，按依赖顺序排序待办，将已完成任务自动归档并保持可搜索，生成经过文件核验的下一步提示词。计划存储为 ROADMAP.jsonl，一份计划可在多个宿主与嵌套 Git 目录间通用。本地由 Node.js 运行，无需服务器或账号；面向单开发者使用。官方基准记录显示其会额外增加约 7-8% 的 token 开销，Codex/Antigravity 会话尚未有测量数据。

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

- 按依赖顺序排序任务并生成文件核验过的下一步提示
- 完成任务自动归档，路线图支持搜索
- 一份计划跨 Claude Code、Codex、Antigravity 与嵌套 Git 目录使用
- 通过 /plugin marketplace 两条命令安装

## 适用场景

- 新会话中恢复项目计划的上下文并确定下一项任务
- 把论文、杂项请求和 issue 收拢进统一路线图
- 计划与代码漂移时核对计划与实际文件

## 场景标签

`提示工程` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L16: Foreman is an add-on for Claude Code, the AI assistant that writes code for you. It remembers your project plan acr
> L36: You need Claude Code 2.1.323 or later, Node.js 22 or later and Git 2.25 or later. Node.js runs Foreman locally, and

## 星数曲线

```mermaid
xychart-beta
    title "V-Songbird/foreman 星数(近 3 点)"
    x-axis ["2026-11-08", "2026-11-29", "2026-12-08"]
    y-axis "stars" 34 --> 37
    line [35, 36, 36]
```

2026-11-08 35 → 2026-12-08 36（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `47833b35cdf4` · [字段定义](../../DATASET.md)*
