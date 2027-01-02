# jeranaias/attnroute

⭐ 29 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/jeranaias/attnroute) · 个人维护

**本地面板查看 Claude Code 用量与成本并减少浪费**

读取 Claude Code 在本地保存的会话记录，生成本地仪表盘展示按日、模型、项目的成本构成，指出具体浪费项（如昂贵模型上的子代理、闲置至缓存过期的会话、过大的上下文）。通过 hooks 缩长命令输出、在上下文压缩后恢复决策笔记，并提供跨 MCP 应用共享的笔记。无网络连接、无依赖，仅需 Python 3.10+。带随机化对照的节省测量脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按日/模型/项目的成本报告，单独区分用户会话与子代理
- 缩短长命令输出：保留首尾、完整文本保留一天，退出码不变
- 上下文压缩后恢复决策笔记、编辑文件与最近测试结果
- 提供 MCP server，可在 Cursor/Codex/Claude Desktop 等应用中配置

## 适用场景

- 查看 Claude Code 花费在哪些模型和项目上
- 定位子代理、闲置会话等具体浪费项并调整设置
- 在多个 AI 编码工具间共享项目决策笔记

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L17: That reads the transcripts Claude Code already keeps on your computer and shows what they cost.
> L74: ||Spend report|Notes|Shorter output|

## 星数曲线

```mermaid
xychart-beta
    title "jeranaias/attnroute 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-12-04 29 → 2027-01-02 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `7b6da70044e7` · [字段定义](../../DATASET.md)*
