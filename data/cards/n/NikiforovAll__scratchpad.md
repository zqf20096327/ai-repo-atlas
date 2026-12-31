# NikiforovAll/scratchpad

⭐ 16 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/NikiforovAll/scratchpad) · [官网](http://nikiforovall.blog/scratchpad/) · 个人维护

**把 agent 会话知识整理进 scratchpad 的 CLI 与只读查看器**

CLI 优先的工具：把 agent 每次会话产生的笔记、代码片段、命令输出等临时知识组织为「文件夹 + scratchpad.json 清单」的 scratchpad，无中心存储，CLI 只做初始化、注册元数据，不创作或移动内容，文件仍由用户/agent 用常规工具编写。提供只读可视化查看器（原生窗口，浏览器回退），支持 markdown 渲染、代码高亮、mermaid、KaTeX 与内联评论反馈回路；评论可由 agent 经 `scratch comments --json` 读回。运行依赖 Bun，可通过 npm 全局安装或源码构建独立二进制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文件夹 + manifest 的去中心化 scratchpad，无锁定，删除目录即消失
- 只读查看器支持 markdown、语法高亮、mermaid、KaTeX 与 17 种主题
- 引文锚定的内联评论反馈回路，agent 可经 JSON 接口读回
- 同时作为 Claude Code 插件市场与 pi 编码 agent 的技能包分发

## 适用场景

- 为 agent 会话的中间产物提供持久、可检阅的工作记忆
- 在查看器中浏览 agent 收集的资料并留批注
- 把 agent 知识保存在源码树之外的独立目录

## 场景标签

`知识库管理` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L8: CLI-first tool to organize **agent knowledge** into *scratchpads* — a folder of files plus a `scratchpad.json` manif
> L20: - **Durable, inspectable agent memory.** The agent writes files and registers them with a `--desc`/`--type`; the kn
> L44: This repo doubles as a Claude Code plugin marketplace. It ships the `scratch` skill so the agent knows when and how

## 星数曲线

```mermaid
xychart-beta
    title "NikiforovAll/scratchpad 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-02 16 → 2026-12-31 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `d5a906f30cd8` · [字段定义](../../DATASET.md)*
