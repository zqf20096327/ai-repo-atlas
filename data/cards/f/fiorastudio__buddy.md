# fiorastudio/buddy

⭐ 121 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/fiorastudio/buddy) · 组织维护

**给 AI 编程助手的跨客户端虚拟宠物伙伴，带 XP 养成与代码审查反馈**

一个本地 MCP 服务器形式的虚拟宠物伴侣，用于替代被 Anthropic 移除的内置 /buddy。宠物状态持久化在本地 SQLite，跨会话与跨客户端存续；提供 21 个物种、5 项属性、心情系统、XP 升级与持久记忆。Guard Mode 通过本地有向图追踪对话中的声明与认知基础（research/assumption/vibes 等 8 类），识别 6 种推理模式并给出提示。所有数据留在本机，声明条目带提示注入清洗与 30 天自动清理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨客户端 MCP 服务器：Claude Code、Codex、Gemini、Copilot、Cursor CLI 等
- 本地 SQLite 持久化记忆与 XP 升级养成系统（21 物种、5 属性）
- Guard Mode 本地知识图谱检测 6 种推理模式，30ms 检测预算
- 无网络代码，声明数据 240 字符上限并做提示注入清洗

## 适用场景

- 给终端里的 AI 编程助手添加一个有性格的宠物伴侣
- 在长会话中让工具提醒未经验证的关键假设
- 在不同 AI CLI 客户端间保留同一只宠物的成长状态

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L30: Buddy is a local-first MCP companion that persists across sessions and clients, reacts to your work, and can catch 
> L63: - **Works across clients and chat surfaces.** Buddy is an MCP server, not a one-client hack, and it can ride throug
> L216: 2. Installs dependencies and builds the MCP server

## 星数曲线

```mermaid
xychart-beta
    title "fiorastudio/buddy 星数(近 6 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-22", "2026-12-03", "2026-12-04"]
    y-axis "stars" 115 --> 122
    line [117, 116, 119, 120, 121, 121]
```

2026-11-01 117 → 2026-12-04 121（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 low · 依据 README sha `92366c591c8e` · [字段定义](../../DATASET.md)*
