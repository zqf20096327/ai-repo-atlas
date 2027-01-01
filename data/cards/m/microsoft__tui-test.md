# microsoft/tui-test

⭐ 359 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/microsoft/tui-test) · [官网](https://tui-test.dev) · 组织维护

**让 AI 代理控制、录制与测试终端 TUI/CLI 应用的工具**

Microsoft 出品的终端自动化工具：控制、检查、测试并录制真实 shell 会话与全屏终端应用，支持 Windows/Linux/macOS。提供 CLI 与 Rust/Python/JavaScript/Go/C/C++ 库绑定，支持会话操作（运行、等待文本、点击、截图、关闭）、生成端到端测试，并可为 AI 代理暴露终端状态的结构化访问与录制能力；另提供以 agent skill 形式安装的技能包。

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

- CLI 支持会话式操作：run/expect/click/screenshot/close
- 提供 Rust、Python、JavaScript、Go、C/C++ 六种语言库
- 支持录制终端视频/GIF 与生成端到端测试
- 提供 Vercel skills CLI 安装的 agent skill

## 适用场景

- 为终端应用编写端到端测试
- 让 AI 代理操作并检查真实 shell 会话
- 录制终端操作过程的视频或 GIF

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: `tui-test` controls, inspects, tests, and records real shell sessions and full-screen terminal apps on Windows, Linu
> L34: ### Agent skill

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/tui-test 星数(近 19 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 322 --> 362
    line [325, 326, 328, 329, 328, 329, 331, 332, 333, 334, 336, 340, 344, 348, 353, 354, 356, 359, 359]
```

2026-12-03 325 → 2027-01-01 359（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `6ea361d37269` · [字段定义](../../DATASET.md)*
