# nocodeanish/write-without-ai-slop

⭐ 3 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/nocodeanish/write-without-ai-slop) · 个人维护

**供 AI agent 加载的写作规范技能：消除 AI 腔**

一个 SKILL.md 格式的 agent 技能，内含英文与德文的写作反模式规则（17 类），提供三种用法：Check 列出问题清单、Rewrite 给出最小改动并附变更说明、Write 让 agent 在写作时即时遵循规则。附一个仅用 Python 标准库的可选脚本 check_text.py 做精确检查（数字、链接、引文等），不发起网络调用。通过 npx skills add、Claude Code 插件命令或复制文件夹安装，声称兼容任何读取 SKILL.md 的 agent。限制：不检测 AI 文本、不教授写作风格、英语德文以外语言仅查部分模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Check/Rewrite/Write 三种模式：问题清单、最小改写、边写边遵循规则
- 17 类反模式规则，覆盖英文与德文（含 du/Sie 混用、英式引号等）
- 可选的 check_text.py 精确检查脚本，仅用 Python 标准库且无网络调用
- 附带 57 个测试用例与评测流程，支持自定义 voice 文件

## 适用场景

- 发布前检查博客或 LinkedIn 帖子里的 AI 写作套路
- 让 agent 改写文案时保留我的语气和具体数字
- 为 Claude Code/Cursor 等 agent 安装写作规范规则

## 场景标签

`提示工程` `AI 写作` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Stop your AI agent from writing like every other AI.
> L22: 1. Install it. It is an agent skill, a folder with a SKILL.md file that agents read.
> L113: - **Check:** ask it to check a draft. You get a list of problems, each with the quoted line and a short fix. Nothi

## 星数曲线

```mermaid
xychart-beta
    title "nocodeanish/write-without-ai-slop 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-06 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `fda948174081` · [字段定义](../../DATASET.md)*
