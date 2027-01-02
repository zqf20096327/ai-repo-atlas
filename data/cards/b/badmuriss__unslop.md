# badmuriss/unslop

⭐ 32 · Python · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/badmuriss/unslop) · 个人维护

**给 LLM agent 用的去 AI 腔写作与检测技能包**

以跨 agent 技能格式分发的写作系统，含 write/edit/detect/score/clean 五种模式：按 Wikipedia AI 写作特征与叙事层指标改写文本、检测 AI 痕迹、五维评分。v3 将机械可判的检查移入 Python/Node 的确定性 gate（仅依赖标准库），另附葡语 AI 风格线性评分模型与 ONNX 检测器。事实完整性为硬规则：改写不得新增原文没有的事实。内置自评 eval 与基准脚本，工作语言为英语与巴西葡语。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- write/edit/detect/score/clean 五模式技能，兼容 Claude Code、Codex、Cursor 等指令文件型 agent
- Python 与浏览器双实现的确定性检查 gate，仅用标准库，含 parity 测试
- 改写硬规则：不得新增原文没有的事实、人名、数字、日期或引语
- 附葡语 AI 风格评分模型与 CPU 可跑的 ONNX 检测器

## 适用场景

- 让我的 agent 写完稿后自动过一遍去 AI 腔检查
- 检测一段文字是否由 AI 生成并给出逐条模式证据
- 按我自己样文的句长、语气、标点习惯校准改写口吻

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3:  A writing system that drafts, edits, audits and scores prose, with a deterministic gate for the mechanical tells.
> L20: Cross-agent skills format. Works with Claude Code, Codex, OpenCode, Cursor, and any agent that can follow an instru
> L49: |**write**|"write a post about X"|brief, voice calibration, draft, unslop pass, rubric, eval, delivery|

## 星数曲线

```mermaid
xychart-beta
    title "badmuriss/unslop 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-17", "2026-12-18", "2027-01-01", "2027-01-02"]
    y-axis "stars" 22 --> 33
    line [23, 24, 23, 24, 32, 32]
```

2026-12-04 23 → 2027-01-02 32（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `5d60cab1e266` · [字段定义](../../DATASET.md)*
