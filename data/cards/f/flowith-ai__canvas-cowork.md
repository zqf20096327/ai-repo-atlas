# flowith-ai/canvas-cowork

⭐ 41 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/flowith-ai/canvas-cowork) · [官网](https://flowith.io/agent) · 组织维护

**让各类 agent 在 CLI/插件中直接操作 Flowith 画布**

Flowith 官方发布的 agent 接入分发仓库：为 Claude Code、Codex、Cursor、Antigravity、DeepSeek Harness、WorkBuddy 等 agent 宿主提供托管 MCP 服务器插件、canvas-cowork 技能与一个零依赖 CLI 作为回退。agent 经此在 Flowith 画布上生成/编辑图片、视频、文本、语音与音乐卡片，读取结果、检索过往画布并管理节点；生成走画布自身路由，模型、限额与计费沿用画布目录。登录经由浏览器一次授权，会话存于本地并自动续期。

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

- 按宿主分发：托管 MCP 插件 + 技能 + 零依赖 CLI 三层形态
- 一行安装命令让 agent 自行完成接入（npx skills add）
- 卡片以 agent 名署名、按画布目录定价计费，实时变更馈送展示
- retry 采用条件数据库更新做幂等声明，避免重复发送

## 适用场景

- 在 Claude Code/Codex 等 CLI agent 里直接生成与整理 Flowith 画布卡片
- 让 agent 打开画布查看生成结果并修正不足
- 通过 CLI 登录多个账号/环境并分别管理会话

## 场景标签

`图像生成` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L10: This repository is Flowith's distribution for every agent host: the per-host plugins for Flowith's
> L11: hosted MCP server, the `canvas-cowork` skill, and the CLI it falls back to.
> L59: Where the hosted MCP isn't available, the skill drives Flowith through a zero-dependency CLI. It runs on

## 星数曲线

```mermaid
xychart-beta
    title "flowith-ai/canvas-cowork 星数(近 3 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-12-06"]
    y-axis "stars" 38 --> 42
    line [39, 41, 41]
```

2026-11-06 39 → 2026-12-06 41（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `1588d0548d76` · [字段定义](../../DATASET.md)*
