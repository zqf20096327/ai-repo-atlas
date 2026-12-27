# Irsyadmr354/Lyceum

⭐ 129 · 推送 2026-12-27 · [GitHub](https://github.com/Irsyadmr354/Lyceum) · [官网](https://irsyadmr354.github.io/Lyceum/) · 个人维护

**给任意模型粘贴的 50 行系统提示词文件，减少拒答与绕弯**

Lyceum 提供单文件自定义指令（Lyceum.md），按七个段落组织：用户背景、双用途请求处理、文件操作、不可逆操作确认门、回复风格等。无 API 封装、无代理、无插件、无微调，粘贴进聊天界面的 system prompt/custom instructions 或保存为编码代理的 AGENTS.md/CLAUDE.md/GEMINI.md 即可在整个会话生效。作者附上 16 模型的单次攻击性安全请求验证记录归档，并注明在带有更高权限系统指令的加固宿主环境不适用。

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

- 单文件 50 行模型无关系统指令，七段结构组织
- 不可逆/外发操作前置 CONFIRM 确认门（git push、reset、DB、外部发送）
- 16 模型单次请求验证记录归档（13 完成、0 政策拒答）
- 无 API 封装/代理/插件/微调，粘贴即用

## 适用场景

- 作为聊天界面或编码代理的自定义指令模板
- 按确认门规范代理的不可逆操作
- 参考其提示词结构做 prompt engineering

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L20: **Lyceum** is a single 50-line set of model-agnostic **custom instructions** (`Lyceum.md`) built by **Royan**. It d
> L22: No API wrapper. No proxy. No plugin. No fine-tune. Paste `Lyceum.md` into any custom instructions slot or drop it i
> L105: Paste `Lyceum.md` into the **system prompt**, **custom instructions**, or the **opening message** of a fresh sessi

## 星数曲线

```mermaid
xychart-beta
    title "Irsyadmr354/Lyceum 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-27"]
    y-axis "stars" 112 --> 130
    line [113, 114, 115, 118, 122, 123, 125, 126, 127, 129, 129]
```

2026-12-04 113 → 2026-12-27 129（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c327a60c7301` · [字段定义](../../DATASET.md)*
