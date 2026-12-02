# illien-dev/quiron

⭐ 69 · Python · AGPL-3.0 · 推送 2026-11-30 · [GitHub](https://github.com/illien-dev/quiron) · [官网](https://quiron.illien.dev/) · 个人维护

**面向 Claude Code/Codex/Cursor 的 AI 文本人性化改写技能，自带量化测量**

一个安装到 Claude Code、Codex、Cursor 等 agent 的技能：接收 AI 生成的草稿并改写，去除 33 类 AI 写作特征，随后用 Python 脚本对 23 项文本指标做测量，与 ChatGPT 出现前发布的真人写作基线（dev.to 博客、WritingPrompts 故事、西语语料等）对比，输出是否落入人类区间的判定，并标记 overshoot 失败模式。仅依赖 Python 3 标准库，无需 API key；支持博客、小说、西班牙语等语域。README 明确禁止用于公开冒充人类写作，不针对 AI 检测器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 33 项 AI 写作特征清单加脚本化 23 指标测量，基线来自 ChatGPT 之前的真人文本
- 含独立可运行的 aimeter.py、audit.py、check.sh、factdiff.py 脚本
- 支持 fiction、西班牙语、YouTube 口播稿等语域切换（QUIRON_BANDS）
- 以 Claude Code 插件形式可通过 /plugin 安装

## 适用场景

- 把自己团队的技术文档、README 改得更像人写的
- 检查邮件或草稿中的 AI 写作痕迹而不改写
- 对西班牙语或小说文本按对应基线做测量

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7:  A skill for Claude Code, Codex and Cursor that rewrites a chatbot's draft so it reads like a person wrote it,
> L17: ChatGPT. It rewrites the prose, then measures the result. You get the rewrite and a
> L65: it's Y" and em dashes where a comma would do. Quirón gives the model a checklist of 33 of


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `f188e6f4c002` · [字段定义](../../DATASET.md)*
