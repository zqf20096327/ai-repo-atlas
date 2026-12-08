# akadeepesh/contextzip

⭐ 34 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/akadeepesh/contextzip) · [官网](https://www.contextzipcli.com) · 个人维护

**把代码库打包发给免费网页 AI 聊天并把改动写回项目的 CLI**

contextzip 提供「打包—回写」双向工作流：cz 扫描项目、按 62 种语言/框架的规则排除依赖、构建产物、缓存与密钥文件，把相关文件打成 ZIP 复制到剪贴板，供用户粘贴进网页版 ChatGPT/Claude/Gemini 对话；AI 回复的 ZIP 由 cz apply 按本地快照做三方合并写回，冲突与截断文件留给用户决策。提供 pip/npm/brew 安装、VS Code 扩展、MCP server 与浏览器端打包页面，打包与回写不发网络请求。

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

- 按 62 种栈识别项目并自动排除 node_modules、构建产物、lockfile 与 .gitignore 内容
- .env、私钥、云凭证等默认排除，可含入但值脱敏为 [REDACTED]，回写时保留真实值
- cz apply 基于本地快照做三方合并，冲突/移动/删除等状态需用户确认
- 打包与回写均在本地完成，无遥测与网络请求

## 适用场景

- 在免费网页版 AI 聊天里针对整个代码库提问，省去手动挑文件打包
- 把 AI 返回的改动自动合并进项目，不覆盖自己未提交的修改
- 需要分享代码给 AI 但不想泄露 .env 与凭证的脱敏打包
- 把 contextzip 注册为 MCP server 供 AI agent 调用

## 场景标签

 · 领域:开发者工具/AI 编码辅助

## 证据(README 行号)

> L6: One command zips the right files for free ChatGPT, Claude or Gemini.
> L22:  Three steps. Pack: cz scans 37,949 files and packs the 62 that matter. Paste: attach the ZIP in an AI chat and get
> L47: |**Brings the changes back**|`cz apply` finds where each returned file belongs and three-way merges it against a sn

## 星数曲线

```mermaid
xychart-beta
    title "akadeepesh/contextzip 星数(近 10 点)"
    x-axis ["2026-11-08", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-19", "2026-11-25", "2026-12-05", "2026-12-06", "2026-12-08"]
    y-axis "stars" 28 --> 35
    line [29, 30, 33, 34, 33, 32, 33, 32, 34, 34]
```

2026-11-08 29 → 2026-12-08 34（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `f61eea96bff3` · [字段定义](../../DATASET.md)*
