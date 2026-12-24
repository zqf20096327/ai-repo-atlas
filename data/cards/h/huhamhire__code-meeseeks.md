# huhamhire/code-meeseeks

⭐ 20 · TypeScript · Apache-2.0 · 推送 2026-11-24 · [GitHub](https://github.com/huhamhire/code-meeseeks) · [官网](https://huhamhire.github.io/code-meeseeks/) · 个人维护 · 中文 README

**个人评审者的本地 AI 代码审查桌面客户端**

基于 Electron 的桌面 GUI，封装社区版 pr-agent 命令行工具：自动发现待评审的 PR/MR，在本地运行 pr-agent 生成审查意见草稿，评审者逐条确认或编辑后再发布回 GitHub/Bitbucket/GitLab。安装包内嵌 pr-agent，无需额外环境；仓库镜像与评论草稿保存在本地工作目录，支持企业内网与 HTTP 代理；提供本地 HTTP API 与跨平台 CLI `meebox` 供外部 agent 集成。提供 Windows 安装包与 macOS arm64 dmg，安装器为 ad-hoc 签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一接入 GitHub / Bitbucket / GitLab（含自托管实例），本地内嵌 pr-agent 运行
- 所有评论须经人工确认/编辑后发布，AI 仅起草（human decides 设计）
- 支持 /describe /review /improve /ask 命令与自然语言驱动的 agent 编排、AutoPilot 预审查
- 多 LLM 供应商配置、本地规则目录注入审查，附带本地 HTTP API 与 meebox CLI

## 适用场景

- 在内网自托管的 Bitbucket/GitLab 上用 AI 起草代码审查意见
- 逐条确认并批量发布 AI 生成的 PR 审查评论
- 通过本地 API/CLI 把 PR 审查能力接入自动化工作流

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L22: Code Meeseeks (internal codename `meebox`) is a **desktop graphical interface (GUI)** for the command-line tool pr-
> L26: - **Human decides** — every comment must be confirmed / edited by the reviewer before it reaches the remote; the AI
> L81: - **Multiple LLM providers** — OpenAI / openai-compatible / DeepSeek / Anthropic / Tongyi Qianwen / Volcengine Ark,

## 星数曲线

```mermaid
xychart-beta
    title "huhamhire/code-meeseeks 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-25 20 → 2026-12-24 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `115a5a920b7b` · [字段定义](../../DATASET.md)*
