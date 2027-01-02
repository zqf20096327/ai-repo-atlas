# zjunlp/SciAtlas

⭐ 187 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/zjunlp/SciAtlas) · [官网](http://sciatlas.openkg.cn/) · 组织维护 · 中文 README

**科研知识图谱检索 CLI：文献综述、想法评估与生成**

面向科研人员的 Python 客户端与命令行工具，通过 API 查询托管在 sciatlas.openkg.cn 的科学知识图谱。支持关键词/语义/标题混合检索、作者关联查找、按年追踪领域趋势；三个长工作流（文献综述、想法评估、想法生成）需完整代码库并配置模型与证据服务，提供 flash/full 两档预算。输出离线 board.html 研究板与 report.md，另提供 JSON 技能预设与供 Codex/Claude Code 等客户端使用的 SKILL.md 任务指令。检索需注册 token，托管服务有七天用量限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种检索模式（hybrid/keyword/semantic/title）与锚点权重、排序参数控制
- 文献综述、想法评估、想法生成三条长工作流（flash/full 两档）
- 离线研究板 board.html 与 report.md 输出，比较多次运行
- JSON 技能预设可自定义，附带 SKILL.md agent 技能包

## 适用场景

- 按主题检索论文并建立阅读清单
- 把一个研究提案与已有文献做对比查重
- 从论文图谱生成研究方向提案
- 让 agent 客户端按研究目标自动执行检索与综述

## 场景标签

`知识图谱` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L5: SciAtlas is a Python client and command-line tool for searching the SciAtlas knowledge graph. Start with a question,
> L124: |`literature-review`|Build a bibliography, outline, evidence packs or review draft|
> L126: |`idea-generate`|Generate research proposals from a paper graph|

## 星数曲线

```mermaid
xychart-beta
    title "zjunlp/SciAtlas 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-26", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 175 --> 187
    line [176, 177, 179, 180, 181, 182, 183, 186, 186]
```

2026-12-04 176 → 2027-01-02 186（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `bc55a10222a0` · [字段定义](../../DATASET.md)*
