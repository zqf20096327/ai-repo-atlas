# Irsyadmr354/Lyceum

⭐ 129 · 推送 2026-12-27 · [GitHub](https://github.com/Irsyadmr354/Lyceum) · [官网](https://irsyadmr354.github.io/Lyceum/) · 个人维护

**供研究者粘贴到各模型的 58 行通用系统提示词文件**

Lyceum 是单个 58 行的模型无关系统提示词文件（Lyceum.md），由 Royan 维护，分为角色、用户背景、请求处理、工作标准、文件处理、行动确认、沟通方式七个部分。定位为攻击/防御网络安全及六个技术领域的研究者背景用户。部署方式为直接粘贴到聊天界面的 system prompt/custom instructions，或以 AGENTS.md/CLAUDE.md/GEMINI.md 文件名放入编码 agent 仓库根目录。不包含 API 封装、代理或微调。README 附带 16 个模型的单次请求验证记录存档，并声明无法覆盖更高权限的宿主系统指令。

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

- 单个 58 行提示词文件，无需 API 封装、代理、插件或微调
- 四类不可逆操作前要求显式 CONFIRM 确认门
- 16 个模型单次验证记录存档（13/16 完成、0 次策略拒绝）
- 可保存为 AGENTS.md/CLAUDE.md/GEMINI.md 供编码 agent 自动加载

## 适用场景

- 为聊天助手配置统一的长会话系统指令
- 在编码 agent 仓库根目录加载统一的工作规范
- 控制不可逆操作（push/重置/数据库删除/外发数据）前的人工确认

## 场景标签

`提示工程` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L20: **Lyceum** is a single 58-line set of model-agnostic **custom instructions** (`Lyceum.md`) built by **Royan**. It d
> L22: No API wrapper. No proxy. No plugin. No fine-tune. Paste `Lyceum.md` into any custom instructions slot or drop it i
> L105: Paste `Lyceum.md` into the **system prompt**, **custom instructions**, or the **opening message** of a fresh sessi

## 星数曲线

```mermaid
xychart-beta
    title "Irsyadmr354/Lyceum 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-28"]
    y-axis "stars" 112 --> 130
    line [113, 114, 115, 118, 122, 123, 125, 126, 127, 129, 129]
```

2026-12-04 113 → 2026-12-28 129（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `14cf6d0a4c93` · [字段定义](../../DATASET.md)*
