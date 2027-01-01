# Q00/ouroboros

⭐ 6,472 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Q00/ouroboros) · [官网](https://ouroboros.page/) · 个人维护 · 中文 README

**AI 编码 agent 的规范先行编排层：访谈澄清目标并核验结果**

Ouroboros 是一个围绕既有 AI 编码 agent 的工作流编排工具：通过多轮访谈澄清需求，把目标写成含可检验验收标准的 spec（Seed），交给用户已有的编码 agent 构建，再逐条核对结果。提供浏览器控制台（Chat/Runs/Connect/Providers 等页面）、MCP 服务器与 ooo CLI，支持 Auto 模式自动补全缺口并执行检查。安装脚本会自动发现并连接本地的 agent 工具；原生 Windows 为实验性，Codex CLI 需 WSL 2。MIT 许可。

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

- 访谈澄清需求并生成带验收标准的 spec（Seed）
- MCP 服务器接入 14 种 agent 运行时（Claude Code、Codex CLI、Gemini CLI 等）
- 浏览器控制台管理运行、连接与模型提供方
- 提供 ooo CLI 命令与 Claude Code 插件安装路径

## 适用场景

- 把模糊需求通过访谈转成可检验的规格再交给编码 agent
- 对 agent 构建结果逐条核对验收标准
- 在多个 agent 宿主间复用同一套规范先行工作流

## 场景标签

`编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L28: Ouroboros helps your AI coding agent build the right thing. It asks you
> L94: Claude Code ·
> L111: The installer connects the ones you have; the console's **Connect** page

## 星数曲线

```mermaid
xychart-beta
    title "Q00/ouroboros 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 6389 --> 6479
    line [6396, 6405, 6408, 6412, 6410, 6411, 6419, 6427, 6430, 6434, 6433, 6438, 6447, 6449, 6450, 6451, 6450, 6452, 6453, 6452, 6451, 6455, 6457, 6460, 6463, 6468, 6472]
```

2026-12-02 6,396 → 2027-01-01 6,472（+76）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `b6be4491c2a0` · [字段定义](../../DATASET.md)*
