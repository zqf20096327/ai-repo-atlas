# stuinfla/Repo-Explainer

⭐ 73 · JavaScript · 推送 2026-11-23 · [GitHub](https://github.com/stuinfla/Repo-Explainer) · [官网](https://repo-explainer-six.vercel.app) · 个人维护

**把 GitHub 仓库转成可视化讲解页的生成工具**

explainmyrepo 读取任意 GitHub 仓库，一次运行产出三个质量门控的工件：一个在线讲解页（含架构图与数据流图）、一个用户可编辑的 GitHub 仓库副本、一个包含向量知识库、搜索 CLI 与 MCP 服务器的 AI 知识包。实现为一个 Claude Code skill 加配套工具，流程含克隆、概念竞争、向量化理解（bge-small-en-v1.5 384 维本地嵌入）、撰写、可视化、组装、评分、部署八步，并带打分不过关的 refine 循环。三种入口：托管网站（公开仓库）、npx CLI（私有仓库）、Claude Code 插件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令产出讲解页、可编辑仓库副本与 AI 知识包（向量库 + 搜索 CLI + MCP 服务器）
- 基于 bge-small-en-v1.5 本地 384 维嵌入构建 RVF 向量知识库
- 双设备截图交给独立视觉评审模型评分，分数不达门槛拒绝部署
- 托管网站 / npx CLI / Claude Code 插件三种入口运行同一 skill

## 适用场景

- 为陌生仓库生成给新人和 AI 看的讲解页
- 给 Claude Code 或 Cursor 提供基于真实源码的知识包
- 为公开仓库零配置生成介绍页面

## 场景标签

`RAG` `向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L38: One GitHub URL in, three quality-gated artifacts out: a live explainer page, a GitHub repo you own, and a downloada
> L46: `explainmyrepo` is not a template filler and not a doc scraper. It's a single Claude Code **skill** that holds the 
> L104: - **Hosted website** — paste a GitHub URL in the browser. **Public repos, zero setup** — the easiest door.

## 星数曲线

```mermaid
xychart-beta
    title "stuinfla/Repo-Explainer 星数(近 11 点)"
    x-axis ["2026-10-30", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02"]
    y-axis "stars" 63 --> 74
    line [65, 66, 64, 67, 68, 69, 68, 71, 72, 73, 73]
```

2026-10-30 65 → 2026-12-02 73（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `bf756ecff949` · [字段定义](../../DATASET.md)*
