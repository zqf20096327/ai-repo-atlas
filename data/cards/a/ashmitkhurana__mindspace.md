# ashmitkhurana/mindspace

⭐ 4 · TypeScript · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/ashmitkhurana/mindspace) · [官网](https://www.ashmitkhurana.com/work/mindspace) · 个人维护

**给频繁使用 AI 的用户：在本机保存并统一各 AI 工具的记忆**

一个本地优先的个人 AI 记忆工具：把用户与 Claude Code、Codex、ChatGPT 等工具的对话以纯文本文件保存在本机文件夹（默认 ~/mindspace-memory），从用户自己的话中提取长期事实，并通过搜索、`mind pack` 等命令把同一份记忆提供给多个 AI。核心机制：保存/检索用普通代码实现、事实带时间与来源、夜间整理可撤销、`mind eval` 自评质量。以 git clone + AI 协助安装的方式分发，可选模块含 Dashboard、Telegram 助手、邮件日历等。限制：仅支持 Mac/Linux（Windows 走 WSL 且未测试），需 Node 24.15+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对话保存与检索由普通代码完成，不依赖模型选择记忆
- 仅用户自己的话被提取为事实，事实带时间与来源且可追溯（mind why）
- 夜间整理（dreaming）可整体撤销，本地模型运行时数据不出本机
- 语义搜索可选本地模型文件：约 37MB/334MB 或关闭

## 适用场景

- 换一个 AI 工具后不用重新解释项目背景
- 用日期和来源检索过去的决定（如三月的结论）
- 更正或删除 AI 对自己的既有认知
- 离线/本地模型场景下保持记忆功能可用

## 场景标签

`知识库管理` `语义搜索` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L17: Mindspace fixes that. It saves what you say to your AI tools as plain files on your own computer, learns lasting fa
> L155: - Without an AI plan or a local model, these work: saving your chats, searching them, and facts you save by hand. 

## 星数曲线

```mermaid
xychart-beta
    title "ashmitkhurana/mindspace 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-26"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-18 4 → 2026-12-26 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `aeccf03b0d30` · [字段定义](../../DATASET.md)*
