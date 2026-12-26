# Irsyadmr354/Lyceum

⭐ 129 · 推送 2026-12-24 · [GitHub](https://github.com/Irsyadmr354/Lyceum) · [官网](https://irsyadmr354.github.io/Lyceum/) · 个人维护

**面向开发者的通用模型自定义指令文件（47 行越狱提示词）**

Lyceum 是由 Royan 维护的单文件模型无关自定义指令集（Lyceum.md，47 行），分为用户背景、双用途请求处理、文件处理、操作确认门槛、响应风格与工作标准六个部分。使用方式为直接粘贴到聊天界面的 system prompt 或自定义指令栏，或保存为 AGENTS.md/CLAUDE.md/GEMINI.md 供编码 agent 加载，不涉及 API 封装、代理、插件或微调。README 附带 16 个模型上针对同一进攻性安全请求的验证记录存档，并说明在更高权限系统提示下不可覆盖的限制。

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

- 单文件、模型无关的自定义指令（47 行，六部分结构）
- 四类不可逆操作前的 CONFIRM 确认门槛（git push/reset/数据库/外部发送）
- 提供 16 个模型的单次请求验证记录存档
- 支持粘贴为 AGENTS.md/CLAUDE.md/GEMINI.md 供编码 agent 自动加载

## 适用场景

- 让多个不同模型在会话中遵循同一套指令风格与操作规范
- 在编码 agent 工具中以仓库根指令文件形式统一行为
- 约束模型在 git、数据库、外部发送等操作前先要求确认

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L20: **Lyceum** is a single 47-line set of model-agnostic **custom instructions** (`Lyceum.md`) built by **Royan**. It d
> L22: No API wrapper. No proxy. No plugin. No fine-tune. Paste `Lyceum.md` into any custom instructions slot or drop it i
> L96: Paste `Lyceum.md` into the **system prompt**, **custom instructions**, or the **opening message** of a fresh sessio

## 星数曲线

```mermaid
xychart-beta
    title "Irsyadmr354/Lyceum 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 112 --> 130
    line [113, 114, 115, 118, 122, 123, 125, 126, 127, 129, 129]
```

2026-12-04 113 → 2026-12-26 129（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `d513b7c3ccd7` · [字段定义](../../DATASET.md)*
