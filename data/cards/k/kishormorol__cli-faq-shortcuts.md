# kishormorol/cli-faq-shortcuts

⭐ 136 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/kishormorol/cli-faq-shortcuts) · [官网](https://kishormorol.github.io/cli-faq-shortcuts/) · 个人维护

**把编码 agent 里重复提问转成可复用 slash 命令的技能**

一个 Agent Skill 加本地 Python 历史提取器：读取 Claude Code、Codex、Cursor 在本机保存的会话历史，列出用户重复输入的提问并计数，由编码 agent 按意图聚类后，将用户选中的提问写成各项目内的 SKILL.md 快捷命令。提取脚本为标准库 Python，无需安装包、API key 或网络调用，默认将粘贴的密钥替换为 [REDACTED]；写操作类命令先做 dry run。支持 macOS/Linux/Windows 安装及 Claude Code 插件方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取本机 Claude Code/Codex/Cursor 三类历史文件并计数重复提问
- 标准库 Python 提取器：无包依赖、无网络调用、密钥自动替换为 [REDACTED]
- 由编码 agent 按意图聚类提问，选中后生成 SKILL.md 快捷命令
- 写/发送类命令先 dry run 并等待确认

## 适用场景

- 把每天重复问编码 agent 的相同请求固定成一条短命令
- 让 AI 按意图聚合不同措辞的同类提问并统计次数
- 团队共享项目内的快捷命令文件

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L11: Agent Skill reads your own history, finds the asks you keep
> L107: Four steps. Collect: a local script lists every prompt you typed and hides the secrets it recognises. Group: your 
> L109: 1. **Collect.** `scripts/extract_asks.py` prints every prompt you typed in the project,

## 星数曲线

```mermaid
xychart-beta
    title "kishormorol/cli-faq-shortcuts 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-15", "2026-12-26", "2026-12-27", "2026-12-28", "2027-01-02"]
    y-axis "stars" 133 --> 138
    line [135, 134, 135, 136, 137, 136, 136]
```

2026-12-04 135 → 2027-01-02 136（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `7e8dc8b9e7c1` · [字段定义](../../DATASET.md)*
