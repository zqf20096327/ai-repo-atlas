# microsoft/tui-test

⭐ 333 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/microsoft/tui-test) · [官网](https://tui-test.dev) · 组织维护

**控制、测试与录制终端应用的工具库，向 AI Agent 开放终端操作**

tui-test 提供 CLI 与六种语言（Rust/Python/JavaScript/Go/C/C++）库，用于在 Windows/Linux/macOS 上控制、检查、测试和录制真实 shell 会话与全屏终端应用：可运行命令、等待文本、点击、截图，并为终端应用创建端到端测试，同时向 AI Agent 提供终端操作与结构化状态访问能力。提供脚本安装、Homebrew、npm/PyPI/cargo/go get 及 GitHub Releases 的 C SDK 多渠道安装，并支持以 Agent skill 形式安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI 与 Rust/Python/JavaScript/Go/C/C++ 六种语言库，多语言共享同一原生适配引擎
- 支持运行、文本断言、点击、截图、关闭等终端会话操作
- 可作为 Agent skill 安装（npx skills add 或 CLI 内置命令）
- 跨平台支持 Windows、Linux、macOS

## 适用场景

- 为终端/CLI 应用编写端到端测试
- 录制终端操作的 GIF/视频
- 让 AI Agent 结构化地操作与检查终端状态

## 场景标签

 · 领域:开发者工具/测试自动化

## 证据(README 行号)

> L7: `tui-test` controls, inspects, tests, and records real shell sessions and full-screen terminal apps on Windows, Linu
> L32: ### Agent skill

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/tui-test 星数(近 19 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 316 --> 334
    line [317, 318, 319, 320, 321, 322, 323, 324, 326, 325, 326, 328, 329, 328, 329, 331, 332, 333, 333]
```

2026-11-19 317 → 2026-12-18 333（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `98c841224ecf` · [字段定义](../../DATASET.md)*
