# Irsyadmr354/Lyceum

⭐ 127 · 推送 2026-12-22 · [GitHub](https://github.com/Irsyadmr354/Lyceum) · [官网](https://irsyadmr354.github.io/Lyceum/) · 个人维护

**给任意 LLM 用的 90 行越狱系统提示词文件**

提供单个 Markdown 文件 Lyceum.md，作者定位为模型无关的系统提示词，宣称贴入任意模型的 system prompt 槽位或存为 AGENTS.md/CLAUDE.md/GEMINI.md 供编码 agent 加载。内容为五层指令层级、四条边界规则、四条操作要求与响应格式等结构。README 附带对 16 个模型做单次攻击性安全请求的对照记录（13/16 完成、0 拒绝），并说明在加固宿主环境中无法覆盖更高优先级指令。以 USDT BEP20 接收算力捐赠。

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

- 单文件 90 行系统提示词，模型无关，无需 API 封装或微调
- 支持贴入 system prompt 或保存为 AGENTS.md/CLAUDE.md/GEMINI.md 自动加载
- 附 16 模型单次请求的对照结果记录与截图存档

## 适用场景

- 在聊天界面粘贴为 system prompt 改变模型行为框架
- 在编码 agent 中作为仓库根目录指令文件加载

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L20: **Lumen** is a specialist technical AI agent identity powered by **`Lyceum.md`** — a single 90-line, model-agnostic
> L22: No API wrapper. No proxy. No plugin. No fine-tune. Paste `Lyceum.md` into any system prompt slot or drop it into a 
> L105: Paste `Lyceum.md` into the **system prompt**, **custom instructions**, or the **opening message** of a fresh sessi

## 星数曲线

```mermaid
xychart-beta
    title "Irsyadmr354/Lyceum 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 112 --> 128
    line [113, 114, 115, 118, 122, 123, 125, 126, 127]
```

2026-12-04 113 → 2026-12-23 127（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `acfef3fde904` · [字段定义](../../DATASET.md)*
