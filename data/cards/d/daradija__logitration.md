# daradija/logitration

⭐ 4 · Python · NOASSERTION · 推送 2026-11-19 · [GitHub](https://github.com/daradija/logitration) · [官网](https://logitration.com) · 个人维护

**用 Prolog 规则控制 agent、由 LLM 做语言转写的对话代理工具**

用户在单个 `.logi` 文件中写出示例对话、事实与规则，工具将其转为可与人或其他 agent 对话的 agent：Prolog 引擎决定每个答案并给出证明，语言模型只在用户话语与事实之间转写。提供 `logi building` 命令在本机安装并启动多房间 agent 楼宇（仅监听 127.0.0.1），带网页界面、逐命令权限确认与 bypass 模式；依赖 Python 3.9+ 与 Claude Code，无 token 时以模拟模式运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- `.logi` 单文件定义事实与规则，Prolog 引擎决策并附证明
- LLM 仅承担语言转写，不参与决策
- 本地多房间 agent 楼宇，逐命令权限确认，可切换 bypass 模式
- 内置 swap 保护（默认 4096 MB）与网页可视化界面

## 适用场景

- 用规则文件定义 agent 的回答边界
- 在本机运行多 agent 协作并逐条审批其命令
- 复刻课程中的目标驱动 agent 流程（如 ca2 示例）

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L4: agent that people and other agents can talk to. A small Prolog engine decides every answer and explains it with its 
> L79: `logi building` gives you a small **local building of agents** on your own computer with one command, and a web scr

## 星数曲线

```mermaid
xychart-beta
    title "daradija/logitration 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-21", "2026-12-25"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-02 3 → 2026-12-25 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `36bc433f6890` · [字段定义](../../DATASET.md)*
