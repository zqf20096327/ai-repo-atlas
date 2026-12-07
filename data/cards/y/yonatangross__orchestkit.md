# yonatangross/orchestkit

⭐ 317 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/yonatangross/orchestkit) · [官网](https://orchestkit.dev) · 个人维护

**为 Claude Code 等编码 agent 提供技能、代理与钩子插件**

以 MIT 许可开源的 Claude Code 插件（marketplace 安装，含 ork 与 ork-extras 两个包），提供技能文件、专职 agent 与跨 28 个生命周期事件的钩子，覆盖代码审查、测试、安全防护（如密钥写入拦截、git 保护）与记忆持久化，同时通过 skills.sh 分发纯技能给 Cursor、Codex、OpenCode 等宿主。README 给出各宿主支持矩阵及实测数据，数据默认写入本地文件，远程同步默认关闭；Context7 MCP 服务器为多数 agent 的前提条件但需用户自装。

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

- 113 个技能、36 个 agent、146 个钩子，跨 8 个编码 agent 宿主
- 钩子覆盖密钥拦截、git 保护、质量门禁等 28 类生命周期事件
- 遥测默认本地落盘，无编译内置远程端点，网络外呼需用户自行配置
- 提供 /ork:setup 向导检测技术栈并推荐 MCP 服务器

## 适用场景

- 让 Claude Code 记住团队的生产模式与偏好，不必每次会话重复说明
- 在提交前自动执行测试与质量门禁检查
- 在 Cursor、Codex 等宿主中复用同一套技能文件
- 为项目开启密钥防泄露与受保护文件守卫

## 场景标签

`Agent 框架` `编码 Agent` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L17: OrchestKit is free and open source (MIT, no account): skills and agents for Claude Code, Cursor, Codex and five mor
> L107: |** 113 Skills**|81 in core `ork` (workflows, FastAPI, React 19, testing, security, database design) and 32 opt-in

## 星数曲线

```mermaid
xychart-beta
    title "yonatangross/orchestkit 星数(近 15 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 297 --> 318
    line [298, 300, 301, 302, 303, 304, 305, 306, 309, 311, 312, 313, 315, 317, 317]
```

2026-11-07 298 → 2026-12-07 317（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `8ce44da80234` · [字段定义](../../DATASET.md)*
