# woldann/exoproc

⭐ 104 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/woldann/exoproc) · 个人维护

**将 AI agent 接入 Windows x64 进程做内存与逆向分析的 MCP 工具箱**

提供单个独立可执行文件 exoproc.exe，通过 MCP 服务器把 AI agent 连接到活的 Windows x64 进程，提供内存读写、模式扫描、MinHook 钩子、线程劫持调用、TinyCC JIT 编译、Capstone 反汇编与窗口截图等 MCP 工具。setup 命令自动检测已安装的 AI agent 并注册 MCP 服务器与配置；也提供 stdio MCP 服务、环境检查等 CLI 子命令，支持从源码用 Bun 构建。仅限 Windows x64，含负责任使用免责声明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件 exoproc.exe 无需 Node.js/Bun 运行时
- setup 自动检测并配置 8 类 AI agent 的 MCP 服务器
- 内存读写/模式扫描/MinHook/线程劫持/TinyCC JIT/Capstone 反汇编等 MCP 工具集
- 提供窗口列举与桌面截图工具

## 适用场景

- 让 AI agent 对我拥有或授权的 Windows 程序做动态分析
- 在逆向工作流中用自然语言驱动内存扫描与反汇编
- 通过 agent 自动化进程检测与钩子操作

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: **One standalone executable (`exoproc.exe`) that connects AI agents directly to live Windows x64 processes — memory 
> L22: This detects your installed AI agents, registers Exoproc's MCP server, and configures agent instructions. Restart y
> L29: ## Supported AI Agents

## 星数曲线

```mermaid
xychart-beta
    title "woldann/exoproc 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-26"]
    y-axis "stars" 102 --> 105
    line [103, 104, 104]
```

2026-11-27 103 → 2026-12-26 104（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `0e3596d72fca` · [字段定义](../../DATASET.md)*
