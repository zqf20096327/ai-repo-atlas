# timwuhaotian/killi

⭐ 61 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/timwuhaotian/killi) · [官网](https://timwuhaotian.github.io/killi/) · 个人维护

**Rust 编写的终端 AI 编码 agent，单二进制极省 token**

面向终端的 AI 编码 agent，以 Rust 编写，分发为 8.8–11.5 MB 的原生二进制（macOS Apple silicon 与 Linux x64/arm64），无需安装运行时。读取代码、运行命令、编辑文件，支持 MCP、子代理、计划模式、技能、hooks 与 AGENTS.md。核心机制是会话内固定系统提示与工具列表、历史只追加，以提升提供商 prompt 缓存命中率（自称 70–90%）。限制：默认无命令审批、不支持 Windows 与 Intel Mac、无 LSP，工具列表会话中不可增减。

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

- 单一原生二进制（8.8–11.5 MB），启动 <10 ms，运行提示约 18 MB 内存
- 会话固定提示与工具列表、历史只追加，自称 70–90% 输入 token 命中 prompt 缓存
- 子代理并行与 swarm（最多 128 个）、计划模式、MCP 网关工具、skills/hooks/AGENTS.md
- macOS Skydive 语音面板可控制本机应用（需视觉模型，macOS 14+）

## 适用场景

- 在终端里让 agent 读代码、改文件、跑测试
- 多代理并行拆分批量编码任务
- 希望降低长会话 token 开销的开发者工作流

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: **killi is a fast, tiny, free and open-source AI coding agent for your terminal**, written in
> L12: in under 10 ms, and uses about 18 MB of memory while running a prompt. It reads your code, runs commands and edits 
> L25: - **No approval prompts by default.** killi runs commands and edits files without asking.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `fec439ab052e` · [字段定义](../../DATASET.md)*
