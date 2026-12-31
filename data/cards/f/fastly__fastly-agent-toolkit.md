# fastly/fastly-agent-toolkit

⭐ 43 · Shell · MIT · 推送 2026-12-11 · [GitHub](https://github.com/fastly/fastly-agent-toolkit) · 组织维护

**面向 AI 编码 agent 的 Fastly 平台技能插件集**

Fastly 官方发布的 Agent Skills 集合，以可移植 Agent Plugin 形式打包（根 plugin.json + skills/ 目录）。包含 fastly、fastly-cli、fastly-fiddle、fastly-stats、fastly-ngwaf、falco、viceroy、fastlike、xvcl 等 11 个技能，每个技能为 SKILL.md 入口加 references/ 详细文档，遵循 Agent Skills 规范并用 skillscheck 校验。技能本身不含 MCP 连接器与认证配置，需按工作流另行安装 Fastly CLI、Falco、curl、jq 等工具并自行配置 Fastly 凭据。MIT 许可，提供 Claude Code、Codex、Perplexity、Gemini CLI、Swival、Qwen Code 等多种 agent 的安装路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11 个技能覆盖 Fastly 服务管理、VCL 开发、Compute 本地运行、流量统计与 NGWAF 审计
- 可移植 Agent Plugin：客户端加载 plugin.json 发现 skills/
- SKILL.md + references/ 结构，符合 Agent Skills 规范
- 纯技能插件，无 MCP 连接器，工具与认证需单独配置

## 适用场景

- 让编码 agent 在项目中操作 Fastly 服务、缓存、WAF 与 TLS 配置
- 在 agent 环境中用 Falco/Viceroy 做本地 VCL 与 Compute 开发测试
- 通过 agent 查询并核验 Fastly 流量统计数据

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A collection of skills for AI coding agents to work with the Fastly platform and edge computing tools.
> L25: Each skill lives under `skills/` with a `SKILL.md` entrypoint and a `references/` directory containing detailed top
> L31: These skills are intended for coding environments that can read project files and run commands.

## 星数曲线

```mermaid
xychart-beta
    title "fastly/fastly-agent-toolkit 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-30", "2026-12-31"]
    y-axis "stars" 36 --> 44
    line [37, 38, 39, 40, 42, 43, 43]
```

2026-12-02 37 → 2026-12-31 43（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `f97ddbdd3a03` · [字段定义](../../DATASET.md)*
