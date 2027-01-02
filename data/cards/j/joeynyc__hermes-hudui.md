# joeynyc/hermes-hudui

⭐ 1,881 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/joeynyc/hermes-hudui) · 个人维护 · 中文 README

**Hermes AI agent 的浏览器端监控仪表盘**

读取 Hermes agent 在 ~/.hermes/ 的持久化数据与 hermes CLI，以 19 个标签页在浏览器中展示 agent 的健康诊断、记忆、技能、会话、成本、模型用量、网关工具路由与插件状态；通过 WebSocket 实时更新。提供 Hermes Replay 功能，将 agent 运行导出为脱敏的 JSON/Markdown/HTML/PNG 分享物并带本地签名。默认仅本地回环监听，支持中英文界面与五套主题。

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

- 19 个标签页覆盖健康、记忆、会话、成本、模型分析与插件管理
- Replay 导出脱敏分享物（JSON/Markdown/HTML/PNG，含 Ed25519 签名）
- WebSocket 实时更新，默认仅本地监听并拒绝跨站请求
- 英文/中文界面切换，五套主题与命令面板

## 适用场景

- 在浏览器中实时查看本地 Hermes agent 的记忆、会话与成本状况
- 导出脱敏的 agent 运行回放用于 issue 或 PR 讨论
- 检查网关托管工具的配置与路由状态

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: A browser-based consciousness monitor for Hermes, the AI agent with persistent memory.
> L39: 19 tabs covering everything your agent knows about itself — executive dashboard, identity, memory, skills, sessions
> L28: **Requirements:** Python 3.11+, Node.js 22.12+, a running Hermes agent with data in `~/.hermes/`

## 星数曲线

```mermaid
xychart-beta
    title "joeynyc/hermes-hudui 星数(近 19 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1865 --> 1883
    line [1866, 1867, 1871, 1873, 1872, 1873, 1875, 1876, 1878, 1876, 1877, 1876, 1877, 1879, 1880, 1881, 1882, 1881, 1881]
```

2026-12-04 1,866 → 2027-01-02 1,881（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `17f8146c1680` · [字段定义](../../DATASET.md)*
