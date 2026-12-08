# volnei/reviewly

⭐ 33 · TypeScript · GPL-3.0 · 推送 2026-11-30 · [GitHub](https://github.com/volnei/reviewly) · 个人维护

**本地优先的 GitHub PR 审查桌面应用，可在本机运行私有 AI**

基于 Tauri 2（Rust + React/TypeScript）构建的桌面应用，将 PR 审查整合为单一流程：按需审查/阻塞/待合并分类的收件箱、变更地图与建议阅读顺序、diff 与讨论同屏、草稿评论跨重启保留，并可将审查提交回 GitHub。AI 部分提供变更简报、引导式审查与按 PR 对话，通过用户本机的 Claude/Codex/Antigravity/Gemini CLI 或自选 OpenAI 兼容端点执行，项目自身不托管 AI 服务。PR 数据缓存在本地 SQLite，凭据存于系统钥匙串。Hobby 版免费开源，Teams 版按用户付费提供组织级协调功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 收件箱按需审查、阻塞、待合并、待回复分类组织
- 变更简报、引导式审查与 Ask AI 三种 AI 工作流
- AI 通过本机 CLI 或自选 OpenAI 兼容端点运行，无托管 AI 服务
- 支持 GitHub Enterprise Server 与仓库范围令牌登录

## 适用场景

- 集中管理多个仓库的 PR 审查请求与队列
- 在本机用自选 AI 助手辅助阅读和理解大型 diff
- 在开启 PR 前对本地分支进行审查
- 组织内共享审查所有权、优先级与 SLA（Teams 版）

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L8:  A fast, local-first desktop workspace for reviewing GitHub pull requests with private AI and optional team coordina
> L28: - **Private AI.** Use Claude, Codex, Antigravity, Gemini or an OpenAI-compatible endpoint you control. Reviewly doe
> L96: |Provider|Execution model|

## 星数曲线

```mermaid
xychart-beta
    title "volnei/reviewly 星数(近 6 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-12", "2026-11-16", "2026-11-28", "2026-12-08"]
    y-axis "stars" 27 --> 34
    line [28, 30, 31, 32, 33, 33]
```

2026-11-08 28 → 2026-12-08 33（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `63e64fab6700` · [字段定义](../../DATASET.md)*
