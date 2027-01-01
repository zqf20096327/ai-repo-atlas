# fournarin/ctx-burn

⭐ 6 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/fournarin/ctx-burn) · [官网](https://www.npmjs.com/package/ctx-burn) · 个人维护

**审计 AI 编码代理第0轮上下文窗口消耗的 CLI 工具**

面向 AI 编码代理用户的命令行审计工具：扫描 Claude Code、Cursor、Windsurf、Cline、Copilot、Gemini CLI 等代理会读取的指令/规则文件（CLAUDE.md、.cursor/rules、AGENTS.md 等）与 MCP 服务器配置，用 o200k_base BPE 离线分词统计启动第0轮注入系统提示的 token 量。--probe 可启动本地 stdio MCP 服务器做实况探测；--budget 可作为 CI 门禁，超标即返回退出码 1。默认完全离线、无遥测。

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

- 零配置 npx ctx-burn 即可审计项目目录
- o200k_base 分词，100% 离线运行（Claude/Gemini 约 5-10% 偏差）
- --probe 并发启动 stdio MCP 服务器实况统计 tools/list schema
- --budget 作为 CI 门禁防止配置膨胀

## 适用场景

- 接入多个 MCP 服务器前先量化第0轮 token 开销
- 在 CI 中设置上下文预算阈值防止配置悄然膨胀
- 对比同一项目在多个 AI 编码代理下的规则文件开销

## 场景标签

 · 领域:开发工具/AI 编码代理配套工具

## 证据(README 行号)

> L3: **Audit the turn-0 context window tax of your AI coding agents before you even type your first prompt.**
> L41: - **Cross-agent pre-flight & CI gate:** Audits all configs simultaneously before opening a session—catching global 
> L66: |`-b, --budget <size>`|Exit with code `1` if turn-0 tokens exceed budget (for CI gates)|—|

## 星数曲线

```mermaid
xychart-beta
    title "fournarin/ctx-burn 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 7
    line [3, 5, 6, 6]
```

2026-12-10 3 → 2027-01-01 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `bae76a1e9e69` · [字段定义](../../DATASET.md)*
