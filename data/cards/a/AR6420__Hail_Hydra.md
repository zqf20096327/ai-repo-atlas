# AR6420/Hail_Hydra

⭐ 53 · JavaScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/AR6420/Hail_Hydra) · [官网](https://www.npmjs.com/package/hail-hydra-cc) · 个人维护

**为 Claude Code 等 AI 编码 CLI 提供 10 个分级 agent 的推测执行框架**

Hail Hydra 是面向 Claude Code、Gemini CLI、Codex CLI 和 GitHub Copilot CLI 的多 agent 工具包，通过一条规范源为各宿主 CLI 生成原生命令载荷。机制上将任务分派给绑定低成本模型的 10 个专职 agent（heads），主模型负责规划、决策与验证，借鉴推测解码的思路在任务级做草稿-验证流程；附带代码库依赖图、基于 CLI 会话日志的真实 token 统计、跨会话持久记忆与 Sentinel 验证扫描。通过 npm 安装。README 中的速度与成本数据为项目自述。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10 个分级 agent（cheap/mid 两档模型）与编排器主模型配合
- Sentinel 验证：快扫后按需升级深度检查
- /hydra:stats 读取宿主 CLI 会话日志报告实际花费
- 一套源码生成 4 种 CLI 的原生命令形式（/hydra:*、$hydra-*、/hail-hydra）

## 适用场景

- 让低成本模型承担代码库探索、测试、文档等子任务
- 多文件并行修改时并行分派多个 agent
- 新项目开工前用 preflight 检查环境与依赖兼容性
- 统计编码会话的真实 token 用量与节省

## 场景标签

`多智能体` `编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L19: **Hail Hydra is a free multi-agent toolkit for Claude Code, Gemini CLI, Codex CLI and GitHub Copilot CLI.** It give
> L29: One canonical source generates a native payload for each host. Use `/hydra:*` on Claude Code and Gemini CLI, `$hydr
> L32: npx hail-hydra-cc@latest

## 星数曲线

```mermaid
xychart-beta
    title "AR6420/Hail_Hydra 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-09", "2026-12-18", "2026-12-27", "2027-01-01"]
    y-axis "stars" 51 --> 55
    line [52, 53, 54, 53, 53]
```

2026-12-02 52 → 2027-01-01 53（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `0e5fa9d79a7b` · [字段定义](../../DATASET.md)*
