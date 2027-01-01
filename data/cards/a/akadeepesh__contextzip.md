# akadeepesh/contextzip

⭐ 40 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/akadeepesh/contextzip) · [官网](https://www.contextzipcli.com) · 个人维护 · 中文 README

**打包代码库供免费网页版 AI 聊天使用并回写改动的 CLI**

面向使用网页版 ChatGPT、Claude、Gemini 做编码的开发者：cz 按检测到的技术栈规则打包相关文件为 ZIP（排除依赖、构建产物、密钥并做脱敏），复制到剪贴板供粘贴；AI 返回 ZIP 后 cz apply 基于本地快照做三方合并写回项目，冲突和截断文件等待用户决定。提供 pip/npm/brew 安装、VS Code 扩展、MCP server 和浏览器版，打包与回写不发起网络请求。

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

- 识别 62 种语言/框架的排除规则，支持 monorepo 多套规则
- cz apply 三方合并回写，含 New/Merged/Conflict 等状态判定
- 密钥排除与 [REDACTED] 脱敏，回写时保留真实值
- 打包与 apply 均在本地运行，无遥测、无网络请求

## 适用场景

- 在免费网页版 AI 聊天里针对整个代码库提问
- 把 AI 给出的多文件改动一次性合并回项目
- 分享代码给 AI 前自动排除并脱敏密钥文件

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L6: One command zips the right files for free ChatGPT, Claude or Gemini.
> L24:  Three steps. Pack: cz scans 37,949 files and packs the 62 that matter. Paste: attach the ZIP in an AI chat and get
> L49: |**Brings the changes back**|`cz apply` finds where each returned file belongs and three-way merges it against a sn

## 星数曲线

```mermaid
xychart-beta
    title "akadeepesh/contextzip 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-23", "2026-12-25", "2026-12-27", "2027-01-01"]
    y-axis "stars" 31 --> 41
    line [33, 32, 34, 35, 37, 38, 39, 40, 40]
```

2026-12-03 33 → 2027-01-01 40（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f0798e309951` · [字段定义](../../DATASET.md)*
