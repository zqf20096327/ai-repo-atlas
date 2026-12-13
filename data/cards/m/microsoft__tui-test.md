# microsoft/tui-test

⭐ 329 · Rust · MIT · 推送 2026-12-12 · [GitHub](https://github.com/microsoft/tui-test) · [官网](https://tui-test.dev) · 组织维护

**为 AI 与开发者提供的 TUI/CLI 会话控制、测试与录制工具**

tui-test 是一个在 Windows/Linux/macOS 上控制、检查、测试并录制真实 shell 会话与全屏终端应用的工具。除 CLI 外提供 Rust、Python、JavaScript、Go 四种语言库。它让 AI agent 能录制终端视频/GIF、执行终端操作、为终端应用创建端到端测试，并结构化读取终端状态。还以 agent skill 形式安装到 AI 编程助手中使用。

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

- CLI 控制会话：运行、expect 断言、点击、截图、关闭
- 提供 Rust/Python/JavaScript/Go 四种语言库
- 可通过 npx skills 或 CLI 安装为 AI agent skill
- 支持录制终端视频/GIF 与结构化读取终端状态

## 适用场景

- 为终端应用编写端到端测试
- 让 AI agent 操控并检查真实终端会话
- 录制终端操作的视频或 GIF
- 从多语言代码中以库形式驱动 TUI 应用

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: `tui-test` controls, inspects, tests, and records real shell sessions and full-screen terminal apps on Windows, Linu
> L37: npx skills add microsoft/tui-test --skill tui-test

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/tui-test 星数(近 17 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 313 --> 330
    line [314, 317, 318, 319, 320, 321, 322, 323, 324, 326, 325, 326, 328, 329, 328, 329, 329]
```

2026-11-14 314 → 2026-12-13 329（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `3f8c4d95a1ac` · [字段定义](../../DATASET.md)*
