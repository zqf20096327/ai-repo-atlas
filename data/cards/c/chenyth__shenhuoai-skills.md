# chenyth/shenhuoai-skills

⭐ 11 · Python · MIT · 推送 2026-08-19 · [GitHub](https://github.com/chenyth/shenhuoai-skills) · [官网](https://www.shenhuoai.com) · 个人维护 · 中文 README

**神火AI的Agent Skill包：让兼容Agent调用虚拟设计师完成图片设计**

神火 AI 的公开 Agent Skill 发布仓库，收录 shenhuoai 技能包。兼容 Agent Skills 规范的 Agent（如 Codex、Claude Code、Cursor）安装后，可通过神火 AI 虚拟设计师完成图片设计：理解 Brief、按擅长方向匹配或选择设计师、向用户追问补充信息、生成最终提示词，并在用户明确要求后发起生图、轮询结果并下载。支持个人 API Key 与 GitHub 渠道试用 Key，凭证以 0600 权限写入本地 .env，正式渠道包含可复算的完整性摘要清单。需要 Python 3.10+ 与对神火 AI 官方 HTTPS 服务的访问。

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

- Agent Skills 规范兼容，提供 Codex/$skill-installer、npx skills CLI、手动复制三种安装方式
- 设计流程含 Brief 整理、设计师匹配/指定、追问补充与最终提示词生成
- 经一次性授权后上传附件作设计素材，生成图片并安全下载到本地
- 个人 API Key 或 GitHub 渠道试用 Key，凭证以 0600 权限写入 .env

## 适用场景

- 在 Codex/Claude Code/Cursor 中用对话完成电商主图等图片设计
- 用照片找擅长发型预览的虚拟设计师生成多个方案
- 已有完整提示词时直接调用生图并下载

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: 神火 AI 的公开 Agent Skill 发布仓库。安装 `shenhuoai` 后，兼容 Agent Skills 规范的 Agent 可以通过神火 AI 的虚拟设计师完成图片设计：理解 Brief、匹配或选择设计师、补充必要信
> L9: - 根据设计需求匹配合适的神火 AI 虚拟设计师，也可按公开名称、ID 或擅长方向选择特定设计师。
> L19: - 使用支持 Agent Skills 规范的 Agent 软件。

## 星数曲线

```mermaid
xychart-beta
    title "chenyth/shenhuoai-skills 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-12 10 → 2027-01-01 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `2e2ffe9f9d4d` · [字段定义](../../DATASET.md)*
