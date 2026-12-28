# SujalXplores/v0.diy

⭐ 172 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/SujalXplores/v0.diy) · [官网](https://v0-diy.vercel.app) · 个人维护

**自托管的开源 v0 工作区，AI 生成 React 应用**

一个自托管的 Next.js 工作区，用户通过描述应用、附加截图或导入 GitHub 仓库/ZIP/本地文件夹来生成 React 应用；生成过程通过 v0 Platform API 完成，生成内容与聊天存储在 v0 侧，本应用存储账户、加密的 API 密钥与聊天归属。每个用户接入自己的 v0 API key，消耗自己的 v0 额度。支持文件编辑流式展示、多端预览、版本恢复、ZIP 下载与部署到 Vercel。要求 Node.js 22+、pnpm 10 与 PostgreSQL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持描述、截图或导入仓库/ZIP/本地文件夹作为生成起点
- 文件编辑与命令流式展示到聊天，可回答问题、批准计划、断点续作
- 多设备布局预览、版本恢复、ZIP 下载与 Vercel 部署
- 生成应用在独立站点以短时效签名令牌加载

## 适用场景

- 自托管一个用 AI 生成 React 应用的构建工作区
- 用截图描述需求生成 React 组件与应用
- 生成后直接下载 ZIP 或部署到 Vercel

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L10: **A self-hosted workspace for building React apps with v0.**
> L27: - **Ship the result.** Download a ZIP or deploy to Vercel. Each user connects their own v0 key and can check their 
> L74: You host the Next.js app and PostgreSQL database. The database stores accounts, encrypted API keys, and chat owners

## 星数曲线

```mermaid
xychart-beta
    title "SujalXplores/v0.diy 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 171 --> 173
    line [172, 172]
```

2026-11-29 172 → 2026-12-28 172（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `1e7e731c2c3e` · [字段定义](../../DATASET.md)*
