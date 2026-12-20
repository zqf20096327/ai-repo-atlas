# akadeepesh/contextzip

⭐ 37 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/akadeepesh/contextzip) · [官网](https://www.contextzipcli.com) · 个人维护

**CLI 工具：为免费网页版 AI 聊天打包代码库并把修改写回**

contextzip 是一个 CLI/VS Code/MCP 工具，把代码库中相关文件打包成 ZIP（按 62 种语言框架规则排除依赖、构建产物与密钥并做值脱敏），供用户粘贴到免费网页版 ChatGPT/Claude/Gemini；AI 回复的 ZIP 通过 cz apply 三方合并写回项目，冲突与截断文件交由用户裁决，全程无网络请求、无需 API key。面向使用免费网页 AI 聊天做编码的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- cz 打包相关文件为 ZIP 并复制到剪贴板，排除依赖/构建产物/密钥（密钥值脱敏）
- cz apply 三方合并写回 AI 修改，冲突/部分文件需用户裁决，本地快照比对
- 识别 62 种语言与框架的排除规则，支持 monorepo
- 提供 CLI（pip/npm/brew/scoop）、VS Code 扩展、MCP server 与浏览器端打包

## 适用场景

- 在免费 ChatGPT/Claude/Gemini 网页聊天中让 AI 修改整个代码库
- 把 AI 返回的文件改动安全合并进本地项目且不覆盖自己的修改
- 打包代码库时自动排除密钥与依赖目录避免泄露

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: No paid plan, no coding agent, no API key.
> L6: One command zips the right files for free ChatGPT, Claude or Gemini.
> L48: |**Stays on your machine**|No telemetry. Packaging and applying make no network requests.|

## 星数曲线

```mermaid
xychart-beta
    title "akadeepesh/contextzip 星数(近 7 点)"
    x-axis ["2026-11-21", "2026-11-25", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-20"]
    y-axis "stars" 31 --> 38
    line [32, 33, 32, 34, 35, 37, 37]
```

2026-11-21 32 → 2026-12-20 37（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f3ce9e086309` · [字段定义](../../DATASET.md)*
