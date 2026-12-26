# YuniqueUnic/a2ui-ask

⭐ 27 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/YuniqueUnic/a2ui-ask) · [官网](https://yuniqueunic.github.io/schemaui/) · 个人维护 · 中文 README

**把 AI agent 的结构化提问变成浏览器表单的交互 UI**

以 agent skill 形式提供：当 Claude Code、Codex、Cursor 等 agent 需要用户选择选项或填写结构化配置时，本工具以 schemaui 为引擎在本地启动 Web 表单，支持校验、默认值、多选、滑块、色选、条件字段等控件，问题与选项可携带 Mermaid 图、SVG 与 Markdown 内容。表单绑定 0.0.0.0，可经手机、SSH 隧道或端口转发访问；默认在工作区按时间戳归档每轮问答，可用 --config record:<topic> 预填后续提问。结果经 stdout 返回，SCHEMAUI_RESULT 给出存档路径。前置依赖 schemaui 二进制，经脚本自动安装并支持 Gitee 镜像回退。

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

- schema 驱动的浏览器表单：滑块、分段控件、单选组、开关、色选器、条件字段
- 问题/选项可携带 Mermaid 图、内联 SVG 与净化 Markdown（x-content / x-options）
- 默认在工作区按主题归档每轮问答，支持 record:<topic> 预填后续提问
- 安装脚本支持 GitHub 不可达时回退 Gitee 镜像

## 适用场景

- agent 子进程无 TTY 时用表单替代终端提问，避免挂起
- 让 Claude Code / Codex / Cursor 在部署配置、需求调研等场景收集结构化输入
- 保留每轮问答记录，便于事后审计 agent 的决策依据
- 经手机或 SSH 端口转发在任意设备上回答 agent 的提问

## 场景标签

 · 领域:开发者工具/agent 交互

## 证据(README 行号)

> L6: Give your AI agent a real UI. When Claude Code, Codex, Cursor, or any other
> L43: 1. **Browser form, not terminal.** The agent spawns a local Web UI

## 星数曲线

```mermaid
xychart-beta
    title "YuniqueUnic/a2ui-ask 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-11-27 27 → 2026-12-26 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b770debc59a1` · [字段定义](../../DATASET.md)*
