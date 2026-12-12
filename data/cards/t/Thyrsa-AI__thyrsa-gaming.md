# Thyrsa-AI/thyrsa-gaming

⭐ 3 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/Thyrsa-AI/thyrsa-gaming) · [官网](https://thyrsa.com) · 组织维护

**给独立开发者/小团队提供 AI 游戏开发后端与方法**

一套开源的 AI 辅助游戏开发后端与工作法，包含四部分：项目大脑（Markdown 模板，AI 每次会话先读取状态、计划与决策）、SQLite 日志（全文检索、只增不删，记录请求、问题、教训与证据）、MCP 服务器与 HTTP API（供 Claude Code、Cursor 等任何 MCP 客户端或脚本读写）、Unity 构建循环（检查镜头、时间序列测试、恢复点）。附 Studio backend 参考实现，覆盖构建记录、资产、玩家存档、Live Ops 与监控模式。核心组件引擎无关，Unity 层为可选。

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

- SQLite 日志全文检索且无删除操作，行只能被标记
- MCP 服务器兼容任何 MCP 客户端（Claude Code、Claude Desktop、Cursor）
- Unity 构建循环含恢复点、检查镜头与 pop test 突变检测
- 全部本地运行，默认 localhost，无托管服务

## 适用场景

- 为 AI 辅助的游戏开发项目建立可检索的决策与失败记录
- 让每次构建都产生可核验的证据而非仅绿色通过
- 管理游戏后端的构建、资产、玩家数据与 Live Ops 模式

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  The open-source AI game development backend.
> L69: |**MCP server**|Lets Claude Code, Claude Desktop, Cursor or any MCP client search and write the journal, fenced to 
> L193: An open-source backend and method for AI-assisted game development: a project brain the AI reads first, a journal 

## 星数曲线

```mermaid
xychart-beta
    title "Thyrsa-AI/thyrsa-gaming 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `be9065b9b053` · [字段定义](../../DATASET.md)*
