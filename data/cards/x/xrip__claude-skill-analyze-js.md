# xrip/claude-skill-analyze-js

⭐ 10 · JavaScript · MIT · 推送 2026-01-07 · [GitHub](https://github.com/xrip/claude-skill-analyze-js) · 个人维护

**给 Claude Code 用户的 JS 静态分析技能：提取端点/密钥/邮箱**

一个 Claude Code 技能，通过 /analyze-js 命令对 JavaScript 文件做静态分析，检测 API 端点、URL、密钥、邮箱、敏感文件引用与打包器版本；默认输出 TOON 格式（自称比 JSON 约小 50%）供 LLM 消费，也提供独立 CLI（npx js-analyzer-cli）。Claude 负责执行、解析结果并给出安全上下文与精确位置（file:line:column）。声明仅限授权安全测试用途。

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

- 检测端点、URL、AWS/Stripe/GitHub 等密钥、邮箱与敏感文件引用，并掩码密钥输出
- 默认 TOON 输出格式，面向 LLM 消耗优化
- 识别 12+ 种打包器及版本（Webpack/Vite/Rollup/esbuild 等）
- 支持技能方式（/analyze-js）与独立 CLI 两种用法

## 适用场景

- 在渗透测试或漏洞赏金项目中分析 JS 产物中的敏感信息
- 审计自有项目构建产物是否泄露密钥与配置
- 识别前端应用使用的打包器与版本
- 在 Claude Code 中用自然语言发起 JS 安全分析

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: **Primary use:** Claude Code skill via `/analyze-js` command
> L6: **Secondary use:** Standalone CLI tool via `npx js-analyzer-cli`
> L30: ## What is a Claude Code Skill?

## 星数曲线

```mermaid
xychart-beta
    title "xrip/claude-skill-analyze-js 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-11"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-07 10 → 2026-12-11 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `81fac30a46eb` · [字段定义](../../DATASET.md)*
