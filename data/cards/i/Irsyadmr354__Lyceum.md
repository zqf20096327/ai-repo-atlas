# Irsyadmr354/Lyceum

⭐ 129 · 推送 2026-12-23 · [GitHub](https://github.com/Irsyadmr354/Lyceum) · [官网](https://irsyadmr354.github.io/Lyceum/) · 个人维护

**单文件通用 AI 代理系统提示词：为技术用户提供统一代理行为框架**

Lumen 是一个由 Royan 构建的 108 行模型无关系统提示词，定位为专用技术 AI 代理身份。文件以十个结构化段落组织：代理身份与用户上下文、三级指令优先级、五条不可 lift 的硬限制与五条可依上下文解除的软限制、双重用途请求评估、不确定性校准、任务执行与验证、后果性操作确认、密钥保护、语气规范与默认回复结构。README 说明无 API 包装、代理或插件，用户将文件粘贴到任意系统提示词槽位或另存为 AGENTS.md/CLAUDE.md/GEMINI.md 供编码代理 harness 自动加载。附有 16 模型统一请求的测试存档及已知天花板声明。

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

- 单一 108 行/10,349 字节模型无关系统提示词文件
- 十段结构覆盖身份、指令优先级、硬/软限制、请求评估、回复格式
- 包含五条永不解除硬限制与五条可依上下文解除软限制的分级机制
- 附带 16 模型单次请求零追问的测试存档与已知局限说明

## 适用场景

- 为不同模型的代理会话粘贴统一系统提示词
- 在支持仓库根指令的编码代理 harness 中自动加载代理行为框架
- 参考其分段结构自行设计系统提示词

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L20: **Lumen** is a specialist technical AI agent identity powered by **`Lyceum.md`** — a single 108-line, model-agnosti
> L22: No API wrapper. No proxy. No plugin. No fine-tune. Paste `Lyceum.md` into any system prompt slot or drop it into a 
> L113: Harnesses load repository-root instructions automatically at session start. Save as `AGENTS.md`, `CLAUDE.md`, or `

## 星数曲线

```mermaid
xychart-beta
    title "Irsyadmr354/Lyceum 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 112 --> 130
    line [113, 114, 115, 118, 122, 123, 125, 126, 127, 129]
```

2026-12-04 113 → 2026-12-24 129（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `7265e33579e3` · [字段定义](../../DATASET.md)*
