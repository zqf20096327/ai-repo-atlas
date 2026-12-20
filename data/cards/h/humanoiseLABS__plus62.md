# humanoiseLABS/plus62

⭐ 20 · TypeScript · MIT · 推送 2026-11-22 · [GitHub](https://github.com/humanoiseLABS/plus62) · [官网](https://humanoise.vercel.app/) · 组织维护

**为 AI 编码 agent 安装印尼开发者人格与护栏层**

npm CLI 工具，向 Claude Code、Antigravity、OpenCode、Cursor 等编码 agent 项目写入 .agentignore/.claudeignore、persona 规则文件与 skills，改变 agent 的回复风格（印尼语 lu/gw 语气）并施加护栏：抑制冗余目录扫描、禁止未测试即声称完成、破坏性操作（rm -rf）前强制确认。通过 --adapter 选择写入目标文件位置，提供 doctor 验证命令与卸载机制，并维护适配器覆盖测试表。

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

- 一条 npx 命令按 agent 适配器写入对应规则文件（CLAUDE.md/AGENTS.md/skills 等）
- 自述包含 Risk Class 0–4 安全护栏，rm -rf 前需确认
- doctor 命令验证安装，manifest 记录写入路径以便卸载
- CI 测试表区分各适配器的已验证/仅文档状态

## 适用场景

- 给 Claude Code 或 Cursor 等编码 agent 配置本地化人格语气
- 限制 agent 冗余扫描文件夹浪费 token
- 要求 agent 在执行破坏性删除前确认

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: Satu command buat ganti gaya handbook HR coding agent lu dengan kejujuran +62 (proyek **HumanoiseLABS**): otomatis p
> L86: **HumanoiseLABS (`@humanoiseLABS`)** builds zero-fluff instruction & guardrail layers for AI coding agents across t
> L119: `--adapter` decides **which files land where**. Pick it from the agent, not from the folder — installing

## 星数曲线

```mermaid
xychart-beta
    title "humanoiseLABS/plus62 星数(近 10 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-20"]
    y-axis "stars" 16 --> 22
    line [17, 18, 19, 20, 19, 21, 20, 19, 20, 20]
```

2026-11-21 17 → 2026-12-20 20（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `1d07e1d3840b` · [字段定义](../../DATASET.md)*
