# SASUKE40/cody

⭐ 11 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/SASUKE40/cody) · [官网](http://edward40.com/cody/) · 个人维护

**面向开发者的 Rust 编码 agent，围绕持久 Python 会话运行**

一个 Rust 编写的编码 agent，核心机制是围绕一个持久的 Python 会话执行代码操作。以单二进制工具分发，支持通过 provider 接入云端模型（如 Gemini，需 API key）或本地 Ollama 模型；`--ask` 模式在每次工具调用前提示确认，README 建议在隔离工作区中使用。安装方式为 shell 脚本，要求 Linux/macOS 与 Python 3、curl，另提供从源码构建、文档与基准测试链接。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 围绕一个持久 Python 会话构建的编码 agent
- 支持 Gemini API key 与本地 Ollama（示例为 qwen3）两种接入路径
- `cody --ask` 在每次工具调用前请求确认
- 附带 TLA+ 模型与基准测试页面

## 适用场景

- 让 agent 修复项目中失败的测试
- 用本地模型解读现有项目代码
- 通过 `cody --continue` 恢复之前的会话继续工作

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: A Rust coding agent built around one persistent Python session.
> L22: **Use an isolated workspace.** Cody runs code with your permissions. `--ask` prompts before each tool call.

## 星数曲线

```mermaid
xychart-beta
    title "SASUKE40/cody 星数(近 6 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-30", "2027-01-02"]
    y-axis "stars" 3 --> 12
    line [4, 5, 8, 10, 11, 11]
```

2026-12-13 4 → 2027-01-02 11（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `a82f2f739778` · [字段定义](../../DATASET.md)*
