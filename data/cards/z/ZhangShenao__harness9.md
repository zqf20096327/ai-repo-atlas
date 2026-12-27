# ZhangShenao/harness9

⭐ 158 · Go · MIT · 推送 2026-12-27 · [GitHub](https://github.com/ZhangShenao/harness9) · [官网](https://zhangshenao.github.io/harness9/) · 个人维护 · 中文 README

**Go 开发者的工具调用 Agent 运行时：SDK/服务器/桌面三形态**

面向 Go 开发者的工具调用 Agent 运行时：为 Agent 配置模型、提示与工具集后，通过 Run/RunStream 获取回答、文本、工具调用与用量，支持 context 取消、回合数、工具超时与并行调用限制。提供三种入口：go get 嵌入 SDK、HTTP/SSE 服务器（含 Web 控制台）、macOS 桌面应用（持久会话、工具审批、Plan/Diff 审查）。README 提及自带自评测报告（SWE-bench Lite，88.7%）及文档与社区资源。Bash 在宿主机执行，沙箱默认 Docker。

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

- Run/RunStream 两种执行入口，支持流式输出与取消
- SDK、HTTP/SSE 服务器、macOS 桌面应用三种运行形态
- 内置文件、shell、web 默认工具（WithDefaultTools）
- 桌面工作区默认 Docker 沙箱 bash 后端，可切换本地执行

## 适用场景

- 在 Go 模块中嵌入工具调用 Agent 能力
- 通过 HTTP/SSE 服务器连接浏览器控制 Agent 会话
- 在桌面应用中审批工具调用并审查变更

## 场景标签

`Agent 框架` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L11: **A tool-calling agent runtime for Go**
> L13: Give an agent a model, a prompt and the tools it may call. Get the answer with `Run` or follow text, tool calls and
> L33: |Embed in Go|`go get github.com/ZhangShenao/harness9/v2` · SDK guide|You select tools and supply conversation histo

## 星数曲线

```mermaid
xychart-beta
    title "ZhangShenao/harness9 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 155 --> 160
    line [156, 158, 159, 158, 158]
```

2026-12-18 156 → 2026-12-27 158（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `8617c71b1cbb` · [字段定义](../../DATASET.md)*
