# modelplan/modelplan

⭐ 71 · Swift · MIT · 推送 2026-12-31 · [GitHub](https://github.com/modelplan/modelplan) · [官网](https://modelplan.ai) · 组织维护 · 中文 README

**macOS 菜单栏面板：管理 AI 编码订阅的额度、重置与模型档位选择**

面向使用 AI 编码订阅（Claude Code、Codex 等）的开发者的 macOS 配额仪表盘：读取各工具的额度窗口、剩余量与重置时间，在本地处理个人用量记录；提供模型能力与各推理档位的成本/耗时对比，并以 ★ 标注推荐档位；日历汇总官方重置公告与高峰/低峰时段。原则声明为只读、匿名、无遥测，从不代用户切换模型或档位。另有网站、CLI、Skill 与 Claude Code/Codex 插件形态，数据发布为 MIT 许可、数据为 CC BY 4.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Mac 菜单栏应用显示配额窗口、剩余量与重置时间，个人数据仅本地处理
- 模型原生推理档位的能力/成本/耗时对比，★ 推荐档位标注
- Claude Code 与 Codex 插件在编码会话中提供额度提示与模型选择建议
- 开放只读 API（无需 key）、llms.txt 与 ICS 日历供自有工具使用

## 适用场景

- 在订阅额度耗尽前规划接下来的编码任务节奏
- 为具体任务选择合适的模型与推理档位以平衡成本
- 跟踪各厂商的低峰时段与官方额外重置公告
- 在 Claude Code 会话中询问剩余额度是否值得提高档位

## 场景标签

 · 领域:开发者工具/AI 编码辅助

## 证据(README 行号)

> L4: See your remaining quota, reset times and model efforts on your Mac, and decide what to run next using checkable pub
> L17: The ModelPlan Mac app (beta) brings your coding tools' quota, models and efforts together in one dashboard. It read
> L108: Public benchmarks, vendor pages, plan rules and news feed a verified, content-hashed publication. The Mac app, web

## 星数曲线

```mermaid
xychart-beta
    title "modelplan/modelplan 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-24", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 38 --> 74
    line [41, 42, 45, 58, 66, 71, 71]
```

2026-12-04 41 → 2027-01-02 71（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `bd3d693cd4c9` · [字段定义](../../DATASET.md)*
