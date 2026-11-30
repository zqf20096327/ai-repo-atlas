# auscaster/silvertongue

⭐ 113 · TypeScript · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/auscaster/silvertongue) · [官网](https://silvertongue.dev) · 个人维护

**为 agent 与 PR 提供名人写作声音的开源目录与 GitHub Action**

Silvertongue 是一个名人写作风格目录：每个声音是 profiles/ 下的一个文件夹，含 VOICE.md（九部分风格规范）与 profile.json（范围、来源、验证状态），格式为 VOICE.md v0。使用方式包括 GitHub Action 的 AI 代码评审（由 Claude Code 的 /code-review 或 Codex 原生评审产生发现，再套用声音表达）、MCP 服务、浏览器扩展与任意 agent 读取。评审结论来自真实工具读码，声音层不改写事实；未验证的社区声音与验证声音分开列出。代码 Apache-2.0，_profiles_ CC BY 4.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 65+ 名人写作声音，每个含 VOICE.md 九部分规范与来源链接
- GitHub Action：真实代码评审发现经声音层表达，失败评审不产生 approval
- 同一 VOICE.md 可用于 agent、浏览器、MCP 客户端与 GitHub Action
- 声音上线前经盲测质量门槛，社区声音需 verified: true 才进入应用目录

## 适用场景

- 给 PR 评审配上名人语气的评论
- 让 agent 或浏览器文本框用指定名人风格改写文案
- 向目录贡献并验证新的写作声音

## 场景标签

`代码审查` `AI 写作` · 领域:编码与开发

## 证据(README 行号)

> L5: An open catalogue of famous writing voices for your agent, your browser and your pull requests.
> L97: Founders and builders, creators, stars, comedians, famous characters, essayists, classic writers and politicians, a

## 星数曲线

```mermaid
xychart-beta
    title "auscaster/silvertongue 星数(近 6 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-19", "2026-11-29", "2026-11-30"]
    y-axis "stars" 100 --> 116
    line [101, 114, 115, 114, 113, 113]
```

2026-11-11 101 → 2026-11-30 113（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `424d00ecfbe9` · [字段定义](../../DATASET.md)*
