# timwuhaotian/killi

⭐ 60 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/timwuhaotian/killi) · [官网](https://timwuhaotian.github.io/killi/) · 个人维护

**面向开发者的终端 AI 编码 agent：单一 Rust 原生二进制**

用 Rust 编写的终端 AI 编码 agent，以单个原生二进制（8.8–11.5 MB）分发，支持 macOS（Apple silicon）与 Linux（x64/arm64），无运行时依赖，启动不足 10 ms，运行一次提示约用 18 MB 内存。核心设计是固定会话内的系统提示与工具列表、历史只追加，使供应商的 prompt 缓存命中率达 70–90%。支持 MCP 服务器、子代理与 swarm、plan mode、skills、hooks、AGENTS.md 与 /undo。限制：默认不审批命令、不支持 Windows 与 Intel Mac、无 LSP。安装通过 curl 脚本或 cargo 从源码构建。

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

- 单一原生二进制分发，无运行时依赖，启动不足 10 ms，约 18 MB 内存
- 固定提示与工具列表加只追加历史，prompt 缓存命中率 70–90%
- 支持 MCP、子代理/swarm（至多 128）、plan mode、skills、hooks 与 AGENTS.md
- macOS Skydive 面板：语音指令跨应用操作，语音本地或 Apple 服务器识别

## 适用场景

- 在终端中让 agent 读取代码、运行命令并编辑文件
- 长会话编码任务中降低 token 开销
- 并行子代理/swarm 批量处理模板化任务
- 通过语音面板用自然语言操作 Mac 应用

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: **killi is a fast, tiny, free and open-source AI coding agent for your terminal**, written in
> L12: in under 10 ms, and uses about 18 MB of memory while running a prompt. It reads your code, runs commands and edits 
> L173: killi is a fast, tiny, open-source AI coding agent for the terminal, written in Rust. It ships as one native binar

## 星数曲线

```mermaid
xychart-beta
    title "timwuhaotian/killi 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-12", "2026-12-17", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 54 --> 61
    line [55, 56, 57, 58, 59, 60, 60]
```

2026-11-27 55 → 2026-12-26 60（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `6154589236ce` · [字段定义](../../DATASET.md)*
