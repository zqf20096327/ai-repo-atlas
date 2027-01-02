# ersingvn/ludra

⭐ 26 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/ersingvn/ludra) · 个人维护

**面向 AI agent 的游戏引擎：游戏即 JSON，可无头自测**

Ludra 是一个以 AI agent 为主要操作者的 2D/3D 游戏引擎：场景以纯 JSON 描述，诊断错误附带可执行的 fix，agent 可通过 headless 模拟、截图、脚本化测试（check/play/test/review/solve/fuzz）自行验证游戏。底层开放 Three.js、Rapier、Web Audio、GLSL 与 Canvas 2D；模拟为固定步长确定性运行。通过 Claude Code 插件、npm 包（@ludra/cli、@ludra/core）或源码方式使用，需 Node.js 22.18+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 游戏以纯 JSON 场景描述，无编辑器与二进制文件
- headless 确定性模拟与脚本化断言测试
- 每条诊断错误附带具体 fix
- 无头截图依赖本机已有 Chrome/Edge/Chromium，不新增依赖

## 适用场景

- 让 Claude 等 agent 按描述生成并自测 2D/3D 游戏
- 为游戏项目建立可复现的自动化测试与审查流程
- 在 CLI 中以 --json 输出做机器可读的构建校验

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: Unity, Unreal and Godot are designed for humans clicking around an editor. Ludra is designed for an agent like Clau
> L42: 6. **Agent-shaped interface.** Plain JSON, short outputs, `--json` everywhere, docs queryable from the CLI, and eve
> L67: ### With Claude Code (recommended)

## 星数曲线

```mermaid
xychart-beta
    title "ersingvn/ludra 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-14", "2026-12-23", "2026-12-26", "2026-12-28", "2027-01-02"]
    y-axis "stars" 20 --> 27
    line [21, 23, 24, 25, 26, 26]
```

2026-12-04 21 → 2027-01-02 26（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `e3cff9b38599` · [字段定义](../../DATASET.md)*
