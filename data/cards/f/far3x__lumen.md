# far3x/lumen

⭐ 70 · Python · MIT · 推送 2026-11-19 · [GitHub](https://github.com/far3x/lumen) · 个人维护

**Lumen 协议官方 CLI：代码贡献激励与本地项目提示词生成**

面向 Python 环境的命令行工具，分两类功能：一是与 Lumen Protocol 后端交互的网络命令，包括设备授权登录、将当前项目分析/清理后提交到 Lumen 网络、查看最近 10 条贡献记录、登出并移除本地令牌；二是纯本地提示词生成命令，将项目组装为提示词复制到剪贴板或保存为 .txt，支持分析公开 GitHub 仓库，并列出最消耗 token 的文件排行。配置通过 config.json 管理，含 use_ai_instructions 等开关。README 未说明网络功能的具体收益机制细节，指向官方文档与白皮书。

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

- 本地模式不发送任何数据，将项目组装为提示词复制或存盘
- 支持克隆公开 GitHub 仓库进行分析
- token 消耗文件排行榜（可指定前 N 条）
- 设备授权/登出流程与贡献历史记录

## 适用场景

- 把当前代码项目快速整理成可粘贴给 LLM 的提示词
- 评估项目中哪些文件最消耗 token
- 向 Lumen 网络提交代码贡献并查看记录

## 场景标签

 · 领域:开发者工具/提示词生成

## 证据(README 行号)

> L3:  The official CLI for the Lumen Protocol & Local Prompt Generation.
> L28: These commands interact with the Lumen Protocol backend.
> L37: Analyzes, sanitizes, and submits the current project to the Lumen network.

## 星数曲线

```mermaid
xychart-beta
    title "far3x/lumen 星数(近 3 点)"
    x-axis ["2026-10-18", "2026-11-20", "2026-12-05"]
    y-axis "stars" 69 --> 72
    line [71, 70, 70]
```

2026-10-18 71 → 2026-12-05 70（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `4c37b972fda6` · [字段定义](../../DATASET.md)*
