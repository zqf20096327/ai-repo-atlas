# kishormorol/cli-faq-shortcuts

⭐ 136 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/kishormorol/cli-faq-shortcuts) · [官网](https://kishormorol.github.io/cli-faq-shortcuts/) · 个人维护

**把重复的编码 agent 提问提取为可复用斜杠命令**

以 Agent Skill 形式分发的开发者工具：本地 Python 脚本读取 Claude Code、Codex、Cursor 的历史记录文件，列出用户重复输入的提问，由编码 agent 按语义聚类并生成 SKILL.md 格式的快捷命令。脚本仅用标准库、无网络调用、无 API key，粘贴过的密钥默认替换为 [REDACTED]。限制包括仅读取本机留存的历史、按文件夹匹配项目、默认过滤超 400 字符的提示词。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取三类 agent 的本地历史并统计重复提问
- 密钥自动替换为 [REDACTED]，脚本无网络调用
- 按语义聚类生成 SKILL.md 快捷命令并提交到项目供团队使用
- 支持 Claude Code 插件方式安装及 Windows（junction 链接）

## 适用场景

- 把每天重复输入的长请求变成如 /sent、/project billing 的短命令
- 查看某项目里自己提问最多的内容和频率
- 让团队共享一套基于项目真实脚本与查询的快捷命令

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L107: Four steps. Collect: a local script lists every prompt you typed and hides the secrets it recognises. Group: your 
> L116: 5. **Write.** Each chosen shortcut becomes a `SKILL.md` in `.claude/skills/`, linked into
> L21: - **Nothing to install but the skill.** The extractor is standard-library Python: no

## 星数曲线

```mermaid
xychart-beta
    title "kishormorol/cli-faq-shortcuts 星数(近 7 点)"
    x-axis ["2026-12-01", "2026-12-09", "2026-12-15", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 133 --> 138
    line [135, 134, 135, 136, 137, 136, 136]
```

2026-12-01 135 → 2026-12-30 136（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `0b9e3b028e92` · [字段定义](../../DATASET.md)*
