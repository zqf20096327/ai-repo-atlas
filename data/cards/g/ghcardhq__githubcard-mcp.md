# ghcardhq/githubcard-mcp

⭐ 15 · MIT · 推送 2026-11-28 · [GitHub](https://github.com/ghcardhq/githubcard-mcp) · [官网](https://githubcard.com) · 组织维护

**让 AI 助手生成 GitHub 个人与仓库卡片的 MCP 服务器**

GitHubCard 提供 MCP 服务器，使 Claude、Cursor、VS Code、Windsurf、Codex CLI、Gemini CLI 等 AI 客户端可调用其工具，基于实时 GitHub 数据生成用于 README、链接预览和社交帖子的个人/仓库卡片图像。支持托管（Streamable HTTP）与本地（npx，需 Node.js 20+）两种运行方式；创建卡片需免费 API key，无 key 时仍可列出模板与调色板。工具覆盖创建、预览、校验、删除卡片与本地 README 写入，免费版每日 100 张并带水印。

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

- 托管端点（Streamable HTTP）与本地 stdio 服务器两种接入方式
- 12 个 MCP 工具：创建/预览/校验卡片、列模板调色板、管理用量与删除
- create_card 幂等，卡片图像实时反映 GitHub 数据
- 失败调用返回稳定 code、retryable 标志与 hint

## 适用场景

- 为 README 添加实时更新的 GitHub 个人/仓库卡片
- 生成仓库链接预览图用于社交分享
- 通过对话让 AI 助手在指定位置插入并维护 README 卡片

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L7: # GitHubCard MCP server
> L9: Let your AI assistant create GitHubCard images: profile
> L13: - **Hosted:** `https://githubcard.com/mcp` (Streamable HTTP). Nothing to install.

## 星数曲线

```mermaid
xychart-beta
    title "ghcardhq/githubcard-mcp 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-03 15 → 2027-01-02 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `74921ebb0639` · [字段定义](../../DATASET.md)*
