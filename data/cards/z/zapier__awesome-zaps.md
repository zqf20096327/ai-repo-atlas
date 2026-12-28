# zapier/awesome-zaps

⭐ 21 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/zapier/awesome-zaps) · [官网](https://docs.zapier.com/sdk) · 组织维护

**可一行安装到 AI agent 的 Zap 自动化模板库**

Zapier 维护的可复用 Zap 模板集合：每个模板文件夹含 SKILL.md（agent 构建步骤）与 workflow.ts（defineDurable 工作流），用户向 agent 粘贴一行提示即可构建、测试并启用 Zap。运行方式为 Zapier 托管的定时、webhook 或应用事件触发，无需自建服务器；连接应用的登录由 Zapier managed auth 处理。也可克隆仓库后通过 Zapier SDK 以 TypeScript 方式读取、修改与部署，同一代码可运行在自有算力上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 Zap 为可读可改可 fork 的纯文件夹（SKILL.md + workflow.ts）
- 粘贴一行提示由 agent 通过 Zapier MCP 构建并启用 Zap
- defineDurable 工作流支持步骤日志、等待回调与重启后恢复
- 托管登录使连接应用无需粘贴 API key

## 适用场景

- 让 AI agent 帮我搭一个定时或事件触发的自动化任务
- 不想自己托管服务器和 cron，让任务在云端持续运行
- 以 TypeScript 代码方式修改并部署现成的自动化模板

## 场景标签

`工作流自动化` `精选清单` · 领域:效率与自动化

## 证据(README 行号)

> L15: Ready-made Zaps you can install by pasting one line into your AI agent. Each one is plain, readable code that runs 
> L17: > **For agents:** awesome-zaps is a library of Zap templates. A Zap runs on Zapier on a schedule (cron), a webhook,

## 星数曲线

```mermaid
xychart-beta
    title "zapier/awesome-zaps 星数(近 11 点)"
    x-axis ["2026-11-29", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-21", "2026-12-25", "2026-12-26", "2026-12-28"]
    y-axis "stars" 6 --> 22
    line [7, 8, 11, 13, 14, 15, 16, 17, 20, 21, 21]
```

2026-11-29 7 → 2026-12-28 21（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `cebd7392c0f9` · [字段定义](../../DATASET.md)*
