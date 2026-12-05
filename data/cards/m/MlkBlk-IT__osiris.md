# MlkBlk-IT/osiris

⭐ 3 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/MlkBlk-IT/osiris) · [官网](https://pypi.org/project/mcp-osiris/) · 个人维护

**面向 AI agent 的缓存感知上下文引擎与状态管理 MCP 服务器**

以标准 MCP 服务器形式运行的上下文管理工具：通过密封清单（SHA256 前缀哈希）让 agent 在多轮间携带稳定状态，提供 reference 剪枝、自适应阈值、循环检测（LoopGuard）、不变量护栏与 token 校准；数据外置到内容寻址存储且不删除，可用 CLI 审计输出无损证明。面向使用 Claude Code、Cursor 等 MCP 客户端的 agent 开发者，本地优先、不绑定模型提供商。安装为 Python 源码方式（uv/pip），提供 146 项测试与基准脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 个 MCP 工具：plan/precheck/observe/recall/checkpoint/handoff
- 基于前缀哈希的缓存感知剪枝，声明 20k token 场景 +71.48% 净节省
- LoopGuard 检测重复调用、失败循环与振荡模式
- 无损验证：SHA256 自校验引用与审计 CLI

## 适用场景

- 为长任务 agent 会话降低 prompt token 消耗
- 检测并阻断 agent 的重复调用与失控循环
- 任务崩溃后用 checkpoint 与恢复模板接续状态
- 对 agent 外置数据做可审计的完整性核验

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L10: **Cache-aware context engine & state governor for AI agents.** Standard MCP server, local-first, independent of any
> L45: OSIRIS does not replace your other MCP servers (filesystem, Git, GitHub, shell, browser…). It **coexists** alongsid
> L241: ### Registration as MCP Server

## 星数曲线

```mermaid
xychart-beta
    title "MlkBlk-IT/osiris 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-05"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-30 3 → 2026-12-05 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `1b0ba9de573a` · [字段定义](../../DATASET.md)*
