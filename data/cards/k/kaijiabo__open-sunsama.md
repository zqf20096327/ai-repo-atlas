# kaijiabo/open-sunsama

⭐ 229 · TypeScript · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/kaijiabo/open-sunsama) · [官网](https://opensunsama.com) · 个人维护

**可由 AI agent 驱动的开源日程规划与时间块工具**

开源每日规划器与时间块工具，提供按日组织的看板、拖拽时间块、专注计时器、任务滚动与重复例程，并支持 Google Calendar/Outlook/iCloud 双向日历同步。AI 侧通过托管 MCP 服务器（OAuth 2.1 + PKCE）暴露 51 个带注释工具，Claude、ChatGPT、Cursor、Claude Code 等 MCP 客户端可读取日程、创建与排序任务、执行时间块；另有 REST API（JWT/作用域 API key）。支持 Docker 自托管与云端使用，提供 Web、桌面（macOS/Windows/Linux）客户端；自托管时桌面与移动端应用不可用，仅能用 Web 应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 51 个 MCP 工具，经托管连接器与本地服务器提供，OAuth 2.1 + PKCE 鉴权
- 按日组织的看板、拖拽时间块、专注计时器与未完成任务滚动
- 全功能 REST API，JWT 或作用域 API key，含 tasks/ideas/user 等读写作用域
- Docker 自托管，附带演示工作区种子脚本

## 适用场景

- 让 Claude/ChatGPT 读取我的日程并自动调整当天任务优先级
- 在看板上做每日计划并用时间块排一周工作
- 自托管规划器，把任务数据留在自己的服务器上

## 场景标签

 · 领域:效率/任务与日程管理

## 证据(README 行号)

> L23: Most planners are closed boxes that your AI assistant can't see into. Open Sunsama is built to be driven by AI as m
> L25: - **🤖 Your AI plans with you.** Claude and ChatGPT can read your schedule, create and prioritize tasks, time-block 
> L27: - **🔓 Open source and self-hostable.** Run it on your own server, read every line, and extend it through a full RES

## 星数曲线

```mermaid
xychart-beta
    title "kaijiabo/open-sunsama 星数(近 25 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 172 --> 234
    line [177, 179, 182, 184, 187, 190, 191, 193, 194, 196, 200, 204, 205, 206, 207, 211, 213, 215, 216, 219, 221, 224, 227, 229, 229]
```

2026-11-20 177 → 2026-12-19 229（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c1eee46458aa` · [字段定义](../../DATASET.md)*
