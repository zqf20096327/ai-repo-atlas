# microsoft/tui-test

⭐ 333 · Rust · MIT · 推送 2026-12-15 · [GitHub](https://github.com/microsoft/tui-test) · [官网](https://tui-test.dev) · 组织维护

**让 AI 代理控制、测试并录制任意 TUI/CLI 应用**

微软出品的终端自动化工具：在 Windows/Linux/macOS 上控制、检查、测试并录制真实 shell 会话与全屏终端应用，支持生成视频/GIF、执行终端操作、编写端到端测试并结构化暴露终端状态。提供 CLI、Agent skill（可经 Vercel skills CLI 安装）以及 Rust/Python/JavaScript/Go/C/C++ 六种语言库，多语言绑定共享同一原生适配器引擎。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI + 6 种语言库（Rust/Python/JS/Go/C/C++）多形态接入
- 提供 Agent skill，通过 npx skills 或 CLI 一键安装给 AI 代理使用
- 支持 expect/click/screenshot 等终端操作的端到端测试流程
- 跨平台（Windows/Linux/macOS）支持与录制视频/GIF

## 适用场景

- 为终端应用编写端到端自动化测试
- 让 AI 代理安全地操作真实 shell 会话
- 录制终端操作生成视频或 GIF 演示
- 以结构化方式读取终端状态做检查

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: `tui-test` controls, inspects, tests, and records real shell sessions and full-screen terminal apps on Windows, Linu
> L37: npx skills add microsoft/tui-test --skill tui-test

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/tui-test 星数(近 18 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 316 --> 334
    line [317, 318, 319, 320, 321, 322, 323, 324, 326, 325, 326, 328, 329, 328, 329, 331, 332, 333]
```

2026-11-18 317 → 2026-12-17 333（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `154d0d195f22` · [字段定义](../../DATASET.md)*
