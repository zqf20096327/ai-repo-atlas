# dzkchen/oh-my-diff

⭐ 20 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/dzkchen/oh-my-diff) · [官网](https://www.ohmydiff.me) · 个人维护

**给 Codex CLI 加 mod 宿主的补丁运行时，用 TypeScript 扩展功能**

在固定的上游 Codex 版本（0.178.x）上打一个补丁，加入一个 mod 宿主，让用户以 TypeScript mod 的形式添加斜杠命令、工具、上下文与界面元素，每个 mod 在独立沙箱进程中运行，运行前展示其源码、许可与权限申请。提供 OMD+（宿主+内置 mods）与 OMD Core（仅宿主）两种安装档；内置分组工具行、状态栏、/mods 管理界面、用量统计、隐私脱敏等 mods。仍运行原 codex 命令，可随时回退到原生 Codex。目前处于 beta。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Codex CLI 的 mod 宿主：mod 为 TypeScript 程序，运行于独立沙箱进程
- 运行前展示 mod 源码、许可与权限申请，用户控制加载
- 内置分组工具行、状态栏、用量统计与隐私脱敏等 mods
- 保留原 Codex 设置、登录与会话，可随时回退

## 适用场景

- 为 Codex CLI 编写自定义命令与工具扩展
- 按需开关 mods 管理编码 agent 的界面与行为
- 对发送给模型的请求做隐私信息脱敏

## 场景标签

 · 领域:开发工具/编码 agent 运行时

## 证据(README 行号)

> L14:  Codex CLI with a host for TypeScript mods: add commands, tools, context and screens without leaving <code>codex</c
> L106: A mod is a small TypeScript program. It can add a slash command, give the model a new tool, add context to a reque
> L154: OMD is upstream Codex plus one patch pinned to a single Codex release. The patch adds a mod host

## 星数曲线

```mermaid
xychart-beta
    title "dzkchen/oh-my-diff 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-07", "2026-12-23"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-11-24 19 → 2026-12-23 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `852e5b617a11` · [字段定义](../../DATASET.md)*
