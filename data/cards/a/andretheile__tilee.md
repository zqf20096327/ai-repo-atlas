# andretheile/tilee

⭐ 3 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/andretheile/tilee) · [官网](https://tilee.app) · 个人维护

**AI 编码代理为家庭搭建与维护可共享的个人小应用**

Tilee 是一块由 tiles（应用）组成的面板：用户用自己的 AI 编码代理以自然语言生成或修改应用（购物清单、预算、家务计划等），Tilee 负责托管运行、存数据和管理分享权限，使用者无需 AI 即可用。构建者一人有 AI 即可，家人/团队共享使用。本地路径可配合开源模型在家用电脑上运行，避免订阅；支持 Docker 部署服务器，本地开发需 Node.js 22+、pnpm、Rust 与 git。当前为 beta 版，数据存在丢失风险。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自然语言驱动的 Builder 修改 tile，保存即生效
- 构建者一人需要 AI，共享者无需 AI 即可使用
- 可在本地运行开源模型（兼容 Ollama/LM Studio/vLLM/llama.cpp）
- tile 版本历史与 30 天内内容撤销

## 适用场景

- 给家庭搭建共同编辑的购物清单与预算应用
- 在本地用开源模型为全家提供聊天与助手服务
- 为小团队快速定制共享的小工具

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L15: Tilee is a board of **tiles**. A tile is an app made for one situation in your life: a shopping list your household
> L94: - **Without a workspace** the hub keeps a board by itself: tiles from the gallery that need no script, sharing, the
> L126: - **Agents:** Claude Code, Codex, GitHub Copilot CLI, Grok Build and the Antigravity CLI connect from the page, wh

## 星数曲线

```mermaid
xychart-beta
    title "andretheile/tilee 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 low · 依据 README sha `1096f495b019` · [字段定义](../../DATASET.md)*
