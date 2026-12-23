# yonatangross/orchestkit

⭐ 324 · Shell · MIT · 推送 2026-12-22 · [GitHub](https://github.com/yonatangross/orchestkit) · [官网](https://orchestkit.dev) · 个人维护

**为 Claude Code 等编程 agent 提供技能、agent 与 hook 的开源插件集**

以 `ork` 插件形式发布的免费开源（MIT）工具集：35 个技能（FastAPI、React 19、测试、安全、数据库设计等工作流）、30 个专用 agent 角色（backend-architect、security-auditor 等）和 10 个 hook（密钥防护、破坏性命令拦截、输出脱敏等）。面向使用 Claude Code、Cursor、Codex 等编程 agent 的开发者，为其提供对项目技术栈的持久化知识。README 给出各 host 的实测支持矩阵（skills/agents/hooks 覆盖度），Claude Code 为完整插件，其他 host 通过 skills.sh 或各平台插件方式安装；Context7 MCP 服务器是 25 个 agent 工具授权的前置条件，但由用户自行配置。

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

- 35 技能、30 agent、10 hook 的单一插件，MIT 许可无需账号
- 8 个编程 host 的实测支持矩阵与安装路径（Claude Code 全量，其他按 host 裁剪）
- 10 个 hook 仅做事故防护：密钥拦截、破坏性命令、网络防护、输出脱敏，无遥测无网络调用
- `/ork:setup` 向导扫描仓库、推荐技能并写入 MCP 配置

## 适用场景

- 在 Claude Code 中免于每次会话重复解释技术栈与规范
- 为 Cursor/Codex/OpenCode 等 host 按需安装技能子集
- 为团队编码工作流添加密钥泄露与破坏性命令的防护层

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L18: OrchestKit is free and open source (MIT, no account): skills and agents for Claude Code, Cursor, Codex and five mor
> L34: Pick the host you actually use. Claude Code is the full plugin (skills + agents + hooks). Cursor gets the same `ork
> L107: |** 30 Agents**|Specialized personas (backend-architect, frontend-dev, security-auditor) — route tasks to the righ

## 星数曲线

```mermaid
xychart-beta
    title "yonatangross/orchestkit 星数(近 16 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23"]
    y-axis "stars" 304 --> 325
    line [305, 306, 309, 311, 312, 313, 315, 317, 318, 319, 320, 321, 322, 323, 324, 324]
```

2026-11-24 305 → 2026-12-23 324（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `13f5ccc08021` · [字段定义](../../DATASET.md)*
