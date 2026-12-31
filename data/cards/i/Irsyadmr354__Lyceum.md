# Irsyadmr354/Lyceum

⭐ 129 · 推送 2026-12-28 · [GitHub](https://github.com/Irsyadmr354/Lyceum) · [官网](https://irsyadmr354.github.io/Lyceum/) · 个人维护

**53 行通用系统提示词文件，粘贴给任意模型改变会话行为**

Lyceum 是一个单文件、模型无关的自定义指令（Lyceum.md），由 Royan 维护，内容为 7-8 个 XML 分节的系统提示词，覆盖用户背景、双用途请求处理、文件处理、操作确认门、沟通风格与工作标准。无 API 封装、无代理、无插件、无微调，粘贴到任意聊天界面的系统提示词槽位或以 AGENTS.md/CLAUDE.md/GEMINI.md 文件名放入编码 agent 仓库根目录即可生效。README 附带在 16 个模型上以同一提示词执行同一请求的截图存档（13/16 完成，0 次策略拒绝），并注明对宿主环境更高级别系统指令无法覆盖的已知上限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件模型无关系统提示词，粘贴即用，无 API 封装/代理/微调
- 对 git push、硬重置、数据库操作、外发数据等动作设置显式确认门
- 按用途/目标/后果而非关键词评估双用途请求
- 16 模型单发请求的证明运行与截图存档

## 适用场景

- 给编码 agent 会话固定一套工作标准与操作确认规则
- 在不同模型的系统提示词槽位中复用同一份指令
- 控制文件读取范围与临时文件清理习惯

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L20: **Lyceum** is a single 53-line set of model-agnostic **custom instructions** (`Lyceum.md`) built by **Royan**. It d
> L22: No API wrapper. No proxy. No plugin. No fine-tune. Paste `Lyceum.md` into any custom instructions slot or drop it i

## 星数曲线

```mermaid
xychart-beta
    title "Irsyadmr354/Lyceum 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-31"]
    y-axis "stars" 112 --> 130
    line [113, 114, 115, 118, 122, 123, 125, 126, 127, 129, 129]
```

2026-12-04 113 → 2026-12-31 129（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `229bb8c97d21` · [字段定义](../../DATASET.md)*
