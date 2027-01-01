# codecoradev/cora-code

⭐ 33 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/codecoradev/cora-code) · [官网](https://codecora.dev) · 组织维护

**开发者的终端 AI 代码审查 CLI：BYOK 接任意模型**

Cora 是以 CLI 为核心的 AI 代码审查与代码智能工具：调用本地代码索引、确定性检查（规则/密钥/安全）与由用户所选模型充当的评审者，返回审查结论、CI 判定与语义搜索。支持 staged/branch/unpushed 三种 diff 范围、pre-commit 钩子、GitHub Actions 及其他 CI 平台，可输出 SARIF 上传 Code Scanning。无 API key 时仍可运行确定性检查，由用户的编码 agent 自行完成 AI 评审。单二进制、无运行时依赖。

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

- BYOK：支持 OpenAI、Anthropic、Groq、Ollama、Z.AI 及任意 OpenAI 兼容 API
- 确定性扫描器无需 LLM 即可运行规则、安全模式与密钥检测
- 18 种语言符号索引 + FTS5/向量/调用图混合语义搜索（RRF 融合），本地 33.5 MB 模型离线可用
- MCP 服务器提供 23 个工具供 AI 编码 agent 调用

## 适用场景

- PR 合并前在 CI 中做质量门禁与安全扫描
- 提交前用 pre-commit 钩子拦截问题
- 让本地编码 agent 在每次提示前获得相关代码上下文
- 跨多个仓库做符号追踪、影响分析与语义检索

## 场景标签

`代码审查` `语义搜索` · 领域:编码与开发

## 证据(README 行号)

> L11: **Cora** is a fast, native CLI for AI-powered code review and code intelligence — in your terminal, CI/CD, git hook
> L104: - 🤖 **Any model** — OpenAI, Anthropic, Groq, Ollama, Z.AI or any OpenAI-compatible API (bring your own key), or no
> L121: - 🔌 **MCP server** — 23 tools for AI coding agents (review, search, brain, debt, trace, dead code, graph query, ag

## 星数曲线

```mermaid
xychart-beta
    title "codecoradev/cora-code 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-21", "2026-12-30", "2027-01-01"]
    y-axis "stars" 30 --> 34
    line [31, 32, 33, 33]
```

2026-12-03 31 → 2027-01-01 33（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `74f508fac8ba` · [字段定义](../../DATASET.md)*
