# mahdidaemon/browsie

⭐ 5 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/mahdidaemon/browsie) · [官网](https://browsie.dev) · 个人维护

**给 AI agent 提供登录态浏览器的自托管工具：登录验证时转手机确认**

自托管的 agent 浏览器运行环境：为 AI agent 提供用户已登录网站的专属浏览器实例，每个 agent 独立浏览器与登录态，任务在一次性容器中运行。遇到登录、验证码或提交前最后一步时，页面推送到手机由用户人工完成。支持 Claude Code、OpenCode 等编码 agent 及任意 OpenAI 兼容 API 或本地模型；提交类操作默认有最后点击守卫；任务结束输出含成本与截图的回执。需 git 与 podman/Docker，仅支持 Linux 与 Windows（经 WSL 2），暂不支持 Mac。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 agent 拥有独立浏览器与登录态，任务运行在一次性容器副本中
- 登录/验证码/最后点击步骤转手机人工完成（human-in-the-loop）
- 提交前最后点击守卫默认开启，可代理执行或人工接管
- 配合代理可在隐身模式下最多 50 页并发读取

## 适用场景

- 让 AI 在已登录的网站上完成重复任务（如比价、发帖）
- 需要人工介入登录或敏感操作确认的浏览器自动化流程
- 个人账户上的批量信息采集与整理

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8: Browsie gives your AI its own browsers, signed in to the sites you choose, on your own computer. You ask in one sent
> L66: ## How it works
> L106: Browsie is for tasks you repeat on your own accounts, with you in control of the logins and the last click.

## 星数曲线

```mermaid
xychart-beta
    title "mahdidaemon/browsie 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `605bcf0e9d7a` · [字段定义](../../DATASET.md)*
