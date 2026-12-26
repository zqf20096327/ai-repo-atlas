# berserkross/urgent-execution-skill

⭐ 3 · HTML · MIT · 推送 2026-12-22 · [GitHub](https://github.com/berserkross/urgent-execution-skill) · 个人维护

**为 AI agent 提供会话级执行提速开关的提示词技能包**

一个纯 Markdown 格式的 agent 技能（skill）交付包：通过消息首行精确输入【急急如律令】或 /urgent 在当前会话开启，输入【return 0】或 /urgent-off 关闭；开启后要求 agent 尽早提问、并行独立任务、把验证置于关键路径，以缩短到可验证交付的时间。不改变模型端点、凭据或权限。自带仅用标准库的 install.py 安装器，支持 Claude Code、DeepSeek Harness、OpenAI Codex、DeepTutor 四个原生主机及十余个通用主机的 generic 安装，可 --uninstall 回滚，修改文件以 *.bak 备份。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 首行精确匹配的会话级 ON/OFF 协议，中英文双令牌等价
- 单文件标准库安装器，3 种令牌 × 2 种范围共 6 种安装方式
- 一个 SKILL.md 适配 Claude Code、DeepSeek Harness、Codex、DeepTutor 及 generic 模式
- 支持 --dry-run、--uninstall 与 *.bak 时间戳备份回滚

## 适用场景

- 给 Claude Code 等编码 agent 临时切换到赶工执行策略
- 通过 AGENTS.md/.agents/skills 给任意可读文件的 agent 加载该规则
- 在网页聊天中粘贴 --print embedded 输出的内嵌提示词

## 场景标签

`提示工程` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L13: `urgent-execution` is a Markdown skill for AI agents. It does not bind to a model, API, tool name, or installation 
> L28: - **Shared core**: one `SKILL.md`, adaptable to Claude Code, DeepSeek Harness, OpenAI Codex, and DeepTutor.

## 星数曲线

```mermaid
xychart-beta
    title "berserkross/urgent-execution-skill 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-20 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5b8df7d991f2` · [字段定义](../../DATASET.md)*
