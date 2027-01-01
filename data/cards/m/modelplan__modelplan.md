# modelplan/modelplan

⭐ 71 · Swift · MIT · 推送 2026-12-31 · [GitHub](https://github.com/modelplan/modelplan) · [官网](https://modelplan.ai) · 个人维护 · 中文 README

**给 AI 编码订阅用户的 Mac 配额仪表盘与模型选择助手**

面向使用 AI 编码订阅的开发者的 macOS 工具：以菜单栏应用、插件、Skill 和 CLI 形式，读取已授权的配额与用量数据并在本机处理，展示剩余额度、重置时间与耗尽预测；基于公开基准构建的校验发布数据提供各模型能力、参考任务成本与★推荐 effort 对比。支持 Claude Code/Codex 插件、npx 安装的 Skill、单文件静态二进制 CLI 及免安装网站。采用只读原则，不自动切换模型或 effort，匿名无遥测。需 Apple silicon 与 macOS 15+。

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

- Mac 应用集中展示各编码工具配额窗口、剩余额度与重置时间
- 各模型原生 effort 的能力/成本/耗时对比，★标记推荐档位
- Claude Code 与 Codex 插件提供 /modelplan:* 命令与状态行
- 免 key 只读 API、llms.txt 与 ICS 日历供外部工具使用

## 适用场景

- 在长任务前判断当前配额窗口能否撑到重置
- 为重构等任务询问该用哪个模型和 effort 档位
- 在一个面板管理 Claude、Codex、Copilot 等多个订阅的用量
- 规划高峰/低谷时段以利用非高峰额外配额

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L17: The ModelPlan Mac app (beta) brings your coding tools' quota, models and efforts together in one dashboard. It read
> L106: Public benchmarks, vendor pages, plan rules and news feed a verified, content-hashed publication. The Mac app, web
> L108: **Principles:** open source (MIT) · read-only · anonymous, no account, no telemetry · quota is read on your machin

## 星数曲线

```mermaid
xychart-beta
    title "modelplan/modelplan 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-24", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 38 --> 74
    line [41, 42, 45, 58, 66, 71]
```

2026-12-03 41 → 2027-01-01 71（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `f0ac57c2e010` · [字段定义](../../DATASET.md)*
