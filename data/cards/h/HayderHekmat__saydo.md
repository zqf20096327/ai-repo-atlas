# HayderHekmat/saydo

⭐ 8 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/HayderHekmat/saydo) · [官网](https://hayderhekmat.github.io/saydo/) · 个人维护

**本地 Rust 单二进制 AI agent 团队编排器，带审批与审计**

用 Rust 编写的本地 agent harness：一个 saydo.exe 在用户选定文件夹内运行小型 agent 团队（co-worker、advisor、Coder、SaydoClaw），采用 plan-first 审批、SHA-256 文件回执与哈希链审计日志，浏览器访问 127.0.0.1 的 Web UI。支持 bring-your-own-model 接入多家 API 与本地运行时，内置 MCP 服务器、技能/例程、语音模式与桌面控制。代理不能离开工作文件夹、只能运行允许前缀的命令。提供 Windows/Linux/macOS 二进制或源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- plan-first 审批：批准前不写文件、不执行命令
- 每个文件写入的 SHA-256 回执、diff 与一键 Revert，哈希链审计日志
- 单 Rust 二进制，无 Node.js/Docker/数据库，forbid(unsafe_code)
- 多后端混编：Claude/Gemini/OpenAI/OpenRouter/Ollama 及 OpenAI 兼容服务器

## 适用场景

- 在本地代码仓库中让 agent 团队按审批流程改代码
- 需要每次文件变更可审计、可回滚的安全 agent 工作流
- 语音或桌面控制方式与本地 agent 交互

## 场景标签

`多智能体` `Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L14: Saydo is a local AI agent harness written in Rust , and a Windows-native voice and desktop agent in the same progra
> L32: Saydo is a local program with a browser UI. It is not a hosted service, and it has no installer: you download a sin
> L42: With **Plan first** the agent looks around read-only and proposes steps. You approve, edit or decline the plan. Unt

## 星数曲线

```mermaid
xychart-beta
    title "HayderHekmat/saydo 星数(近 6 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-27", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 9
    line [3, 4, 5, 7, 8, 8]
```

2026-12-24 3 → 2027-01-02 8（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `63db36624a3a` · [字段定义](../../DATASET.md)*
