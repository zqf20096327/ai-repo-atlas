# gofenix/miao

⭐ 3 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/gofenix/miao) · [官网](https://community.obsidian.md/plugins/miao) · 组织维护 · 中文 README

**Obsidian 开源 AI 写作插件：行内改写、边栏评论与库内聊天**

以 Obsidian 社区插件形式运行，调用本机已登录的 AI CLI（Pi、Claude Code、Codex、Antigravity、OpenCode）完成写作与编辑：`/ai` 从光标处续写或就地改写选中文本，选中段落后可 @ 某个 agent 在边栏评论中讨论并编辑，库聊天（vault chat）可检索旧笔记并一次编辑多个文件。支持人机同时编辑，冲突时三方合并保留用户文本、agent 版本存为草稿；每段显示最后编辑者并可检查运行记录与撤销。插件自身不发起网络请求，模型调用走用户已有 CLI 登录与模型配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- `/ai` 行内续写与就地改写选中文本
- 边栏评论中 @ 多个 agent 参与同一线程讨论
- 人机同时编辑，三方合并保留用户文本、agent 版本存为草稿
- 逐段作者归属展示与编辑检查、调整、撤销

## 适用场景

- 在 Obsidian 写作时让 AI 就地续写或改写某段文字
- 选中段落并 @ Claude/Codex 在边栏讨论修改建议
- 跨整个知识库检索相关笔记并批量编辑多个文件
- 与 agent 同时编辑同一笔记并保留各自版本

## 场景标签

`AI 写作` `知识库管理` · 领域:内容生成

## 证据(README 行号)

> L7: Miao is an open-source Obsidian plugin for writing Markdown with Claude Code, Codex, Pi, Antigravity, and OpenCode.
> L9: Select a sentence and ask `@Claude` or `@Codex` for feedback in the margin. Type `/ai` to rewrite a passage in place
> L30: Miao runs locally installed CLI agents using your existing login and model configuration:

## 星数曲线

```mermaid
xychart-beta
    title "gofenix/miao 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `090cb3703970` · [字段定义](../../DATASET.md)*
