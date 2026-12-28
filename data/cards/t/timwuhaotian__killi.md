# timwuhaotian/killi

⭐ 61 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/timwuhaotian/killi) · [官网](https://timwuhaotian.github.io/killi/) · 个人维护 · 中文 README

**终端里的 Rust 编写 AI 编码 agent，单二进制低内存运行**

以 Rust 编写的终端 AI 编码 agent，分发为单个原生二进制（8.8–11.5 MB，macOS 与 Linux），无需安装运行时，启动低于 10 ms，运行单个 prompt 约占 18 MB 内存。读取代码、运行命令并编辑文件，支持 MCP、子 agent、plan 模式、skills、hooks 与 AGENTS.md。机制上固定系统提示与工具列表、历史只追加，以提升 provider prompt 缓存命中率（README 称 70–90%）。默认不弹审批提示，以 /undo 与 git 兜底；不支持 Windows 与 LSP。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 单原生二进制分发，8.8–11.5 MB，无需运行时
- 固定提示与工具列表设计，README 称 prompt 缓存命中 70–90%
- 子 agent/群集（最多 128）、plan 模式、MCP、hooks、AGENTS.md
- Skydive 面板：macOS 上语音驱动操作应用（需 macOS 14+ 与视觉模型）

## 适用场景

- 在终端中让 agent 读写代码、跑命令并修测试
- 长时间编码会话中控制输入 token 开销
- 多会话并行协作与后台任务管理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: **killi is a fast, tiny, free and open-source AI coding agent for your terminal**, written in
> L12: in under 10 ms, and uses about 18 MB of memory while running a prompt. It reads your code, runs commands and edits 
> L14: servers, subagents, plan mode, skills, hooks and `AGENTS.md`.

## 星数曲线

```mermaid
xychart-beta
    title "timwuhaotian/killi 星数(近 8 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-12", "2026-12-17", "2026-12-22", "2026-12-25", "2026-12-27", "2026-12-28"]
    y-axis "stars" 54 --> 62
    line [55, 56, 57, 58, 59, 60, 61, 61]
```

2026-11-29 55 → 2026-12-28 61（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `1ce45f5d7449` · [字段定义](../../DATASET.md)*
