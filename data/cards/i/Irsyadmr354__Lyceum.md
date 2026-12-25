# Irsyadmr354/Lyceum

⭐ 129 · 推送 2026-12-23 · [GitHub](https://github.com/Irsyadmr354/Lyceum) · [官网](https://irsyadmr354.github.io/Lyceum/) · 个人维护

**一份粘贴即用的 49 行模型无关系统提示词文件**

Lyceum 是单个 Markdown 文件形式的 model-agnostic custom instructions，包含用户背景、双用途请求处理、文件处理、操作确认门、回复风格、工作标准六节。无 API 封装、无代理、无微调，粘贴到系统提示词/custom instructions 槽位即可对整个会话生效，也可存为 AGENTS.md/CLAUDE.md/GEMINI.md 供编码 agent 加载。作者附带 16 模型的单次跑通存档与已知局限说明（更高级别系统指令场景无法覆盖）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 49 行系统提示词，六节结构（用户背景/双用途处理/文件处理/确认门/回复风格/工作标准）
- 四类不可逆操作的 CONFIRM 确认门（git push、reset、数据库、外部发送）
- 16 模型同提示词单次请求的存档验证记录
- 支持粘贴到聊天界面或以 AGENTS.md/CLAUDE.md/GEMINI.md 供 agent 加载

## 适用场景

- 给聊天模型设定一套贯穿会话的工作规范
- 给编码 agent 仓库根目录提供统一指令文件
- 按确认门机制在高风险操作前要求用户确认

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L20: **Lyceum** is a single 49-line set of model-agnostic **custom instructions** (`Lyceum.md`) built by **Royan**. It d
> L22: No API wrapper. No proxy. No plugin. No fine-tune. Paste `Lyceum.md` into any custom instructions slot or drop it i

## 星数曲线

```mermaid
xychart-beta
    title "Irsyadmr354/Lyceum 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 112 --> 130
    line [113, 114, 115, 118, 122, 123, 125, 126, 127, 129, 129]
```

2026-12-04 113 → 2026-12-25 129（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `f1fef69db19d` · [字段定义](../../DATASET.md)*
