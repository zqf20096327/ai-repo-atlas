# dzkchen/oh-my-diff

⭐ 20 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/dzkchen/oh-my-diff) · [官网](https://www.ohmydiff.me) · 个人维护

**给 Codex CLI 加 mod 宿主的运行时，用 TypeScript 扩展功能**

在上游 Codex CLI 基础上打一个补丁，加入 mod 宿主，让用户用 TypeScript 编写 mod 来添加斜杠命令、工具、请求上下文与界面元素，且保留原有 Codex 设置、登录与会话，可随时回到原生 Codex。提供 OMD+（含内置 mod）与 OMD Core（仅宿主）两种安装配置，内置分组工具行、状态栏、/mods 管理屏、隐私脱敏、用量统计等 mod，另含实验性 mod。基于 Rust，支持 Apple Silicon Mac 与 64 位 Linux，处于 beta 阶段。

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

- 以 TypeScript mod 机制扩展 Codex CLI，每个 mod 运行在独立沙箱进程
- /mods 屏幕列出并开关已安装 mod，mod 运行前展示源码与权限
- 内置隐私脱敏、按请求的用量统计（context/cache/cost/quota）等 mod
- 保留原 Codex 设置与会话，可随时回退到原生 Codex

## 适用场景

- 在 Codex CLI 中添加自定义命令与工具而不改动 Codex 本体
- 对发送给模型的请求做秘密与个人数据脱敏
- 查看每次请求的上下文、缓存与费用用量
- 按需开关 mod 定制编码代理的界面与行为

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14:  Codex CLI with a host for TypeScript mods: add commands, tools, context and screens without leaving <code>codex</c
> L154: OMD is upstream Codex plus one patch pinned to a single Codex release. The patch adds a mod host

## 星数曲线

```mermaid
xychart-beta
    title "dzkchen/oh-my-diff 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-07", "2026-12-26"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-11-27 19 → 2026-12-26 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `15486bb11594` · [字段定义](../../DATASET.md)*
