# akadeepesh/contextzip

⭐ 39 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/akadeepesh/contextzip) · [官网](https://www.contextzipcli.com) · 个人维护

**打包代码库供免费网页 AI 聊天使用并回写改动**

一个 CLI 工具（含 VS Code 扩展、MCP server、浏览器版），将代码库中相关文件打包为 ZIP 供用户粘贴到 ChatGPT、Claude、Gemini 等网页聊天，AI 返回 ZIP 后用 `cz apply` 做三方合并写回项目，保留用户自身修改并标记冲突。按 62 种语言/框架的规则排除依赖、构建产物与密钥文件（含 .env 值脱敏）。打包与应用阶段无网络请求，无需 API key 或付费计划。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双向流程：cz 打包 ZIP 到剪贴板，cz apply 三方合并回写
- 62 种语言/框架栈识别与 monorepo 规则，排除 .gitignore 及构建产物
- 密钥排除与 .env 值 [REDACTED] 脱敏，回写时保留真实值
- 提供 pip/npm/brew 安装、VS Code 扩展、MCP server 与浏览器打包

## 适用场景

- 把代码库发给网页版 ChatGPT/Claude 做修改而不用手动复制文件
- AI 回复的文件改动自动三方合并进项目并处理冲突
- 分享代码给 AI 前自动剔除密钥与敏感文件

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6: One command zips the right files for free ChatGPT, Claude or Gemini.
> L24:  Three steps. Pack: cz scans 37,949 files and packs the 62 that matter. Paste: attach the ZIP in an AI chat and get
> L49: |**Brings the changes back**|`cz apply` finds where each returned file belongs and three-way merges it against a sn

## 星数曲线

```mermaid
xychart-beta
    title "akadeepesh/contextzip 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 31 --> 40
    line [33, 32, 34, 35, 37, 38, 39, 39]
```

2026-11-27 33 → 2026-12-26 39（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `2c19aaaabef1` · [字段定义](../../DATASET.md)*
