# volcengine/volcengine-agent-toolkit

⭐ 50 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/volcengine/volcengine-agent-toolkit) · 组织维护 · 中文 README

**给 AI coding agent 用的火山引擎技能市场：管理云资源**

火山引擎团队维护的 skill marketplace，面向 Claude Code、Codex、Cursor、Gemini CLI、OpenCode 等 AI coding agent。默认只装核心插件（计费、ve CLI、故障诊断、文档检索、find-skills、反馈），其余按产品域拆为存储、数据库、网络、安全等可选插件，由 volcengine-find-skills 通过统一 catalog 按需安装单个 skill。提供两个远程 MCP 服务：API 检索调用与沙箱脚本，以及方舟图片视频生成，支持 tiny/read/confirm/full 四档调用策略，安装脚本支持 GitHub 与 CDN 双源并校验 SHA-256。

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

- 核心插件默认安装，40+ 可选 skill 按火山引擎产品域拆分、按需安装
- 内置两个远程 MCP 服务：API 调用/沙箱脚本与方舟图片视频生成
- 调用方标识规则（VE_CALLER_TYPE/NAME、VE_SKILL_NAME）自动注入
- 安装脚本自动探测 GitHub，不通时走 CDN 并校验 SHA-256

## 适用场景

- 用 Claude Code/Codex 等对话式管理火山引擎云资源
- 排查火山引擎 ECS、网络、数据库等故障
- 通过方舟 MCP 生成图片和视频
- 检索火山引擎官方文档与 API 规格

## 场景标签

`视频生成` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: 火山引擎团队维护的 skill marketplace，面向 Claude Code / Codex / OpenCode / Cursor / Gemini CLI
> L48: |`volcengine-cli`|`volcengine-core`|使用 ve 管理火山引擎资源；TOS、方舟、TLS 任务引导到对应产品技能，并通过 ve tosutil、ve arkcli、ve volclog 执行。|
> L145: 提供 API 检索与调用（`search_api`、`get_api_parameters`、`call_api`）、托管沙箱脚本编排（`run_script`）和公开文档检索（`search_docs`、`fetch_docs

## 星数曲线

```mermaid
xychart-beta
    title "volcengine/volcengine-agent-toolkit 星数(近 13 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-15", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 37 --> 51
    line [38, 39, 40, 41, 42, 44, 45, 46, 47, 48, 49, 50, 50]
```

2026-11-24 38 → 2026-12-23 50（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `a1054d57e629` · [字段定义](../../DATASET.md)*
