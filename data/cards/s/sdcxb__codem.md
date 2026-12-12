# sdcxb/codem

⭐ 11 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/sdcxb/codem) · [官网](https://github.com/sdcxb/codem/blob/master/docs/project-guide/README.md) · 个人维护 · 中文 README

**Windows 桌面 AI 编程工作台，Agent 循环可视化可审查**

基于 Tauri v2、Rust、React 构建的 Windows 桌面 AI 编程工作台，把对话、计划步骤、工具调用、diff 与检查结果放进同一窗口。提供 ReAct 循环、Plan/Goal 模式、三档安全审批、上下文压缩与三层记忆、子智能体与任务中心、Git 面板、MCP/技能/插件扩展、PPT 生成与知识笔记本等 16 个能力域。会话以 JSONL + SQLite 存储。支持 Windows 10/11 x64 安装包，也可从源码运行；使用需配置模型供应商的 API Key 或登录小米 MiMo 账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 图形化 Agent 循环：计划步骤、工具卡、上下文水位、错误与完成态均在界面展示
- 模型供应商覆盖 MiMo、OpenAI、Anthropic、DeepSeek、Moonshot、Gemini、Ollama 及自定义 OpenAI 兼容接口
- 三层记忆、Context OS 压缩、Memory Graph、CodeGraph 语义检索
- 支持子智能体、跨会话委派、远程网关与 Android 本机模式

## 适用场景

- 在桌面上以对话方式让 Agent 完成 reads/编辑/运行代码的任务并复查每一步
- 长任务拆解为阶段并用证据验收后审批执行
- 管理多个项目的任务、Issues 与 Git worktree
- 通过手机或微信接入同一个 Agent 会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  Windows 桌面 AI 编程工作台
> L31: Codem 不是把终端输出套进一个聊天窗口。它把 Agent 循环做成可以看见、可以介入、可以复查的桌面工作台：
> L108: - 模型供应商：MiMo、OpenAI、Anthropic、DeepSeek、Moonshot、Gemini、Ollama、自定义 OpenAI 兼容接口；支持多套 Provider 配置、模型下拉切换、方案面板。

## 星数曲线

```mermaid
xychart-beta
    title "sdcxb/codem 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-12"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-09 11 → 2026-12-12 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `1d9f96c7dcf4` · [字段定义](../../DATASET.md)*
