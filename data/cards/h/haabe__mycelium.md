# haabe/mycelium

⭐ 55 · Python · MIT · 推送 2026-11-27 · [GitHub](https://github.com/haabe/mycelium) · [官网](https://github.com/haabe/mycelium/blob/main/docs/get-started.md) · 个人维护

**给 AI 编码代理加发现流程门禁的 Claude Code 插件**

Claude Code 插件，在编码代理写第一行源码前强制回答四个发现问题（问题是什么、谁有、假设什么、什么能证伪），答案以 YAML 规格写入仓库；此后代理创建新文件需交付菱形及理由记录，密钥文件阻止提交推送。依赖 Claude Code 登录运行，文件与技能可移植到 opencode、Codex、Cursor。常驻约六千 token/会话。仍处 pre-1.0，schema 与技能名在次版本间变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 首文件门禁：未回答四个发现问题前代理无法新建源文件
- 交付菱形机制：建产品前须写下理由，支持 prototype 声明豁免
- 阻止代理提交写入文件中的密钥，且无关闭开关
- 六层结构图（Purpose 到 Market 反馈），画布以纯 YAML 留存

## 适用场景

- 周末 vibe coding 前强制写下假设，避免做出没人要的东西
- 让 AI 编码代理在写代码前先记录构建理由到 git
- 团队在代理工作流中引入 discovery 与 DORA 度量

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: Built on Claude Code, where the gates are structural. The files and skills port to opencode, Codex and Cursor.
> L48: Nothing is held in a repo until Mycelium is set up in it. `/mycelium:start` does that, and a repo you clone may alr

## 星数曲线

```mermaid
xychart-beta
    title "haabe/mycelium 星数(近 9 点)"
    x-axis ["2026-10-29", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-26", "2026-12-01"]
    y-axis "stars" 46 --> 56
    line [47, 48, 50, 47, 51, 52, 54, 55, 55]
```

2026-10-29 47 → 2026-12-01 55（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `63b5468aea58` · [字段定义](../../DATASET.md)*
