# AlicanKaya192/Phoenix

⭐ 3 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/AlicanKaya192/Phoenix) · [官网](https://alican-kaya.com/) · 个人维护

**统一窗口管理 Claude/Codex/Gemini/本地模型的桌面 agent 客户端**

面向 Windows 与 Android 的开源桌面程序，把多个 AI agent 汇入同一窗口：通过唤醒词启动语音请求，agent 可操作本机程序（点击、输入、截图），屏幕顶部 island 显示执行步骤；支持多聊天并排、分支/子聊天、@ 调用其他 agent、模型路由、计划先行审批、定时消息。本地模型仅支持聊天、不可操作电脑；语音与 computer use 目前仅 Windows 可用，且默认关闭、需逐项授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一接入 Claude Code、Codex CLI、Antigravity CLI 与 Ollama/LM Studio/llama.cpp/vLLM/Jan 本地模型
- 唤醒词语音 + island 窗口实时展示 agent 执行步骤
- computer use 权限体系：命令规则、密码框遮挡、Docker 容器隔离、审计与策略文件
- 多聊天并排、分支、@ 跨 agent 调用与自定义 agent 定义

## 适用场景

- 用自然语言让 agent 操作电脑完成编码等任务
- 在多个 AI 订阅账号间切换并排使用
- 接入本地模型进行纯聊天
- 通过权限规则与容器隔离管控 agent 行为

## 场景标签

`模型网关` `多智能体` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A desktop program that answers to its name, uses your computer for you and brings your AI agents into one window.
> L88: |Agent|How it runs|
> L93: |Local models|With Ollama, LM Studio, llama.cpp, vLLM or Jan; they only chat and use no tools|

## 星数曲线

```mermaid
xychart-beta
    title "AlicanKaya192/Phoenix 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `c2c7776ea1b1` · [字段定义](../../DATASET.md)*
