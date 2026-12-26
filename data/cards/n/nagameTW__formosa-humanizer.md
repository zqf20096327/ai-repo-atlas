# nagameTW/formosa-humanizer

⭐ 30 · Markdown · MIT · 推送 2026-12-23 · [GitHub](https://github.com/nagameTW/formosa-humanizer) · 个人维护 · 中文 README

**把 AI 生成中文改写成台湾用语风格的 agent 技能**

以 Markdown 指令形式提供的 AI agent 技能，移植自 blader/humanizer，把 AI 写的中文改写为台湾用语与中文标点，并依据对照表侦测混入的中国大陆用语。共定义 49 种改写模式，覆盖 AI 词汇、西化标点、填充片语等痕迹类别。支持上传到 Claude.ai/Claude Desktop、以 Claude Code 外挂或 Skills CLI（npx skills）装入 Codex CLI 等环境；不含 hook 或 MCP server，不执行程序，只改写交来的文字，不生成或补写内容。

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

- 49 种改写模式，含中文专属类别（中国用语混入、标点西化等）
- 以 Markdown 指令运行，无 hook 与 MCP server，不要求 agent 执行程序
- 支持 Claude.ai、Claude Desktop、Claude Code 外挂与 Skills CLI 四种安装方式
- 附中国用语对照表 references/zh-cn-glossary.md 供侦测

## 适用场景

- 把 AI 写的繁体中文文章改成台湾用语与中文标点
- 在 Claude Code 中对文档文件直接去除 AI 写作痕迹
- 改写文案时压缩冗长、含糊的 AI 式句式

## 场景标签

`AI 写作` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L8: 把 AI 寫的中文改得像台灣人寫的。這是給 AI agent 使用的技能（skill），以台灣用語和中文標點重寫 blader/humanizer，並會找出混進文字裡的中國用語。支援 Claude.ai、Claude Desktop
> L12: **可以放心試用。** 技能是 Markdown 指令，沒有 hook 與 MCP server，也不要求 agent 執行程式。他只改寫交給他的文字，不補原文沒有的事實。文字由你使用的 AI 服務處理，不會傳給本專案。移除方式也
> L135: 偵測要點在 SKILL.md，中國用語對照表在 references/zh-cn-glossary.md。

## 星数曲线

```mermaid
xychart-beta
    title "nagameTW/formosa-humanizer 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-12", "2026-12-16", "2026-12-26"]
    y-axis "stars" 26 --> 32
    line [27, 28, 29, 30, 31, 30, 30]
```

2026-11-27 27 → 2026-12-26 30（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `0ee95e8b155a` · [字段定义](../../DATASET.md)*
