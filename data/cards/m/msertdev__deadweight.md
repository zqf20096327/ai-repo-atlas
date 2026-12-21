# msertdev/deadweight

⭐ 18 · Rust · MIT · 推送 2026-11-21 · [GitHub](https://github.com/msertdev/deadweight) · [官网](https://github.com/msertdev/deadweight) · 个人维护

**审计 Claude Code 配置的 token 开销与未用项的 CLI 工具**

用 Rust 编写的单一二进制 CLI，读取 Claude Code 在本地的会话记录（~/.claude/projects/），量化每次请求在用户输入前携带的 token 开销，并逐项归因到具体的 plugin、skill、MCP server 或 hook；扫描最近 30 天 transcript 判断实际使用情况，用 fix/scope/undo 命令禁用未用项、按项目收敛加载范围，所有写操作需确认且有备份与回滚。默认只读、无网络请求、不读取密钥；fix 在会话数少于 5 时拒绝运行。也可作为 Claude Code 插件在会话内调用。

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

- 从 API 计费用量实测每请求开销并归因到各 plugin/skill/MCP server
- fix/scope/undo 可撤销的清理命令，全程备份且不删除任何内容
- scope 按项目使用记录把插件/skill 限定到实际使用的项目
- 支持作为 Claude Code 插件在会话内自审计（/deadweight）

## 适用场景

- 排查 Claude Code 每请求 token 开销的来源
- 清理从未使用的 skills、插件与 MCP server
- 把只在个别项目使用的插件收敛到对应项目加载

## 场景标签

`代码审查` `LLM 可观测性` · 领域:编码与开发

## 证据(README 行号)

> L5: Every plugin, skill, MCP server and hook you install adds text to *every single request* Claude Code sends, before y
> L106: Claude Code keeps a transcript of every session in `~/.claude/projects/`. Alongside the conversation it records wh
> L140: **Is it affiliated with Anthropic?** No. It's an independent open-source tool that reads files Claude Code writes 

## 星数曲线

```mermaid
xychart-beta
    title "msertdev/deadweight 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-21"]
    y-axis "stars" 15 --> 19
    line [16, 18, 18]
```

2026-11-22 16 → 2026-12-21 18（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `856c2144e4d0` · [字段定义](../../DATASET.md)*
