# yangchen0226/lingo-ai

⭐ 9 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/yangchen0226/lingo-ai) · [官网](https://lingo.newpm.ai) · 个人维护 · 中文 README

**给产品经理托管 AI 生成的 HTML 原型，并提供批注、PRD 与 MCP 接入**

可私有化部署的 HTML 原型托管系统：拖入 Claude Code / Cursor / Codex 等工具产出的单页 HTML 或多页 ZIP，生成永久短链与版本热更新，自动解析页面路由生成交互式全景画布。访客可在分享页定点图钉批注，AI 识别批注合理性并生成修改提示词，未配置 API Key 时回退本地规则引擎。内置远程 MCP Server 与 6 个工具，供外部 Agent 以 PAT 或独立源码鉴权码读写原型；含 RBAC、TOTP 双因素后台。默认嵌入式 SQLite，生产可用 Docker Compose + PostgreSQL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 拖拽 HTML/ZIP 即生成永久短链，同链热更新与版本回滚
- 静态与 JS 渲染双引擎解析页面路由，生成全景画布
- 访客批注 + AI 合理性分析，输出可直接给 Coding Agent 的提示词
- 内置远程 MCP Server 与 stdio 桥接包，支持 lgs_ 源码鉴权码免注册拉取

## 适用场景

- 把 AI 生成的多页原型发给老板/研发评审并收集定点批注
- 用全景画布梳理多页原型的页面流转结构
- 让外部研发通过 MCP 只读拉取原型源码而不暴露账号与历史版本
- 私有化部署团队内部的原型托管与评审平台

## 场景标签

 · 领域:产品研发协作工具

## 证据(README 行号)

> L27: **Lingo AI（灵果）把整条链路做成了一个可私有化部署的轻量开源系统**，零外部依赖即可跑起来，开箱支持中 / EN 双语。
> L44: - **双引擎 LLM 适配**：支持任意 OpenAI 兼容模型（DeepSeek / Qwen / GPT / NewAPI），流式 SSE 输出；未配置 API Key 时自动回退本地确定性规则引擎。
> L46: ### 4. 原生远程 MCP Server & Agent Skill（`Claude Code` / `Cursor` / `Codex`）

## 星数曲线

```mermaid
xychart-beta
    title "yangchen0226/lingo-ai 星数(近 5 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 10
    line [4, 5, 8, 9, 9]
```

2026-12-09 4 → 2027-01-02 9（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `581142d54270` · [字段定义](../../DATASET.md)*
