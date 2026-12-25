# mehrad-dm/mastermind

⭐ 23 · Shell · MIT · 推送 2026-12-05 · [GitHub](https://github.com/mehrad-dm/mastermind) · [官网](https://mastermind.mehrad.me) · 个人维护

**给 AI 编码工具注入工程判断与自检纪律的 Markdown 知识包**

MasterMind 是一组纯 Markdown 文件，为 Claude Code、Cursor 和 Codex 三种 AI 编码工具提供默认选择、决策方法与完成前自检的流程规范；通过预建索引按任务只加载相关小文件以减少 token 用量，并随使用记录经验自我更新。安装用 npx 运行 CLI（需 Bash、Git、Node 18+），按项目隔离或全局共享，可提交到仓库供团队共用；仅支持这三种工具，不接线其他工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 预建 ROUTER.md 索引按需加载文件，README 称每任务减少约 65% token
- 纯 Markdown 无包依赖，无服务需运行；CLI 约 16 KB
- 每项目独立 brain（.mastermind/）可提交共享，--shared 切换全局
- 可选 Claude Code Mod 插件：不可逆操作前确认、检测过度声称

## 适用场景

- 让 Claude Code/Cursor/Codex 在写完代码后先验证再宣布完成
- 让 AI 编码助手学习并遵循团队代码库的实际约定
- 为多个项目配置共享或各自独立的 AI 编码规范

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L14: > **Make your AI coding assistant trustworthy.** MasterMind is plain Markdown that gives **Claude Code,
> L67: **First, you need an AI coding tool**: MasterMind is the brain that plugs into one. If you don't have one yet, inst

## 星数曲线

```mermaid
xychart-beta
    title "mehrad-dm/mastermind 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-26 23 → 2026-12-25 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `bb712e9f4ac0` · [字段定义](../../DATASET.md)*
