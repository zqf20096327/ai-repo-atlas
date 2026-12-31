# kishormorol/cli-faq-shortcuts

⭐ 136 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/kishormorol/cli-faq-shortcuts) · [官网](https://kishormorol.github.io/cli-faq-shortcuts/) · 个人维护

**把重复的编码 agent 提问转成斜杠命令的本地历史提取技能**

一个面向编码 agent（Claude Code、Codex、Cursor）的 Agent Skill：本地 Python 脚本读取三个工具的会话历史，列出用户重复输入的请求并自动脱敏；再由编码 agent 按语义聚类，用户挑选后生成 SKILL.md 斜杠命令写入项目。提取器仅用标准库、无网络调用、无 API key；写操作类命令需先干跑确认。限制包括仅读取本机保留的历史、按文件夹匹配项目、长于 400 字符的提示被过滤。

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

- 本地历史提取，自动替换粘贴的密钥为 [REDACTED]，无网络调用
- agent 按语义聚类重复提问并给出置信度与读写属性表
- 生成的快捷方式以 SKILL.md 形式提交，可供团队共享
- 支持 macOS/Linux/Windows 安装及 Claude Code 插件方式

## 适用场景

- 把每天反复输入的同一类编码请求变成短命令
- 在团队项目中沉淀可提交共享的 agent 技能
- 查看某项目里自己最高频的提问清单

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L13: It works in Claude Code, Codex and Cursor.
> L107: Four steps. Collect: a local script lists every prompt you typed and hides the secrets it recognises. Group: your 

## 星数曲线

```mermaid
xychart-beta
    title "kishormorol/cli-faq-shortcuts 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-09", "2026-12-15", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 133 --> 138
    line [135, 134, 135, 136, 137, 136, 136]
```

2026-12-02 135 → 2026-12-31 136（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `51fe3042efca` · [字段定义](../../DATASET.md)*
