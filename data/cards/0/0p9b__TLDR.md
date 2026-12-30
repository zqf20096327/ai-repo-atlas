# 0p9b/TLDR

⭐ 23 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/0p9b/TLDR) · [官网](https://0p9b.github.io/TLDR/) · 个人维护

**给 AI 编码代理注入精简回答规则的提示工具**

TLDR 是一套安装到 AI 编码代理规则文件中的提示规则，让代理的散文类回答变得简短：提供 lite/full/ultra/off 四档精简级别，默认 ultra。安装器检测机器上已有的编码代理并在其规则文件中追加规则（不替换原有内容），支持 Claude Code、Codex、Gemini 等 43 个代理；部分代理新会话自动生效，其余需每次输入 /tldr。安全警告、代码、工具调用与用户语言保持原样。经 npm/npx 分发，也提供无 Node 依赖的 install.sh 路径。作者注明规则每请求增加约 450 输入 token，未测量完整编码会话的开销。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 43 个 AI 编码代理，安装器自动检测并追加规则
- 四档精简级别（lite/full/ultra/off），可按会话或全局配置
- 安全警告、代码、提交与工具调用保持完整
- 无遥测、无账户、无服务器

## 适用场景

- 让编码代理的回答去掉寒暄与冗余解释
- 对 Claude Code 逐一开启精简回答
- 无 Node 环境时仅复制提示文件到代理规则目录

## 场景标签

`提示工程` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L4:  Short answers from your AI coding agent, with the code, commands and safety warnings left whole.
> L24: The installer finds the coding agents on your machine and sets up each one. It adds to the rules files you already 

## 星数曲线

```mermaid
xychart-beta
    title "0p9b/TLDR 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-21", "2026-12-30"]
    y-axis "stars" 21 --> 24
    line [22, 23, 23]
```

2026-12-01 22 → 2026-12-30 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b95940c7c338` · [字段定义](../../DATASET.md)*
