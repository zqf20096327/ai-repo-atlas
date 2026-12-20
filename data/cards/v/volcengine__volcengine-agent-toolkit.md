# volcengine/volcengine-agent-toolkit

⭐ 48 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/volcengine/volcengine-agent-toolkit) · 组织维护 · 中文 README

**给 AI coding agent 用的火山引擎技能市场：管云资源、查文档**

火山引擎团队维护的 skill marketplace，面向 Claude Code、Codex、Cursor、Gemini CLI、OpenCode 等 AI coding agent。默认仅安装核心插件（账单、CLI、故障排查、文档检索、技能发现、反馈），其余按火山引擎产品域（存储、数据库、网络、安全等 10 个 plugin）拆分为可选 skill，由 volcengine-find-skills 按需安装。通过 `ve` CLI 转发产品命令，Agent 调用需注入调用方标识环境变量；另内置两个远程 MCP 服务（API 调用沙箱、方舟图片视频生成），支持 tiny/read/confirm/full 四档调用策略。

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

- 44 个 skill 按 10 个火山引擎产品域组织，核心插件默认安装
- volcengine-find-skills 内置完整 catalog，按需安装单个 skill 并校验结果
- 内置 volcengine 远程 MCP：API 检索/调用、沙箱脚本编排、文档检索，带 confirm/read 等调用策略
- 支持 macOS/Linux/WSL/Git Bash/Windows 一条命令安装，GitHub 不通自动走 CDN

## 适用场景

- 在 Claude Code/Codex 里用自然语言管理火山引擎云资源
- 排查火山引擎 ECS、网络、数据库的故障与配额问题
- 检索火山引擎官方文档并生成多语言 SDK 示例
- 通过方舟 MCP 生成图片和视频

## 场景标签

`编码 Agent` `视频生成` `图像生成` · 领域:编码与开发

## 证据(README 行号)

> L5: 火山引擎团队维护的 skill marketplace，面向 Claude Code / Codex / OpenCode / Cursor / Gemini CLI
> L50: |`volcengine-find-skills`|`volcengine-core`|列出全部火山引擎技能，供 Agent 选择并安装当前缺失的能力。|
> L7: `volcengine-find-skills` 统一发现和安装。

## 星数曲线

```mermaid
xychart-beta
    title "volcengine/volcengine-agent-toolkit 星数(近 13 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-15", "2026-12-20"]
    y-axis "stars" 35 --> 49
    line [36, 37, 38, 39, 40, 41, 42, 44, 45, 46, 47, 48, 48]
```

2026-11-21 36 → 2026-12-20 48（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b18e00811b93` · [字段定义](../../DATASET.md)*
