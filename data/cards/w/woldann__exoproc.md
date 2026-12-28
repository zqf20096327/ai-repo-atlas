# woldann/exoproc

⭐ 104 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/woldann/exoproc) · 个人维护

**把 AI agent 连接到 Windows x64 进程的 MCP 逆向工具箱**

单个独立可执行文件 exoproc.exe，通过 MCP server（21 个 stdio 工具）让 AI agent 对活动的 Windows x64 进程执行内存读写、模式扫描、MinHook detour、线程劫持、NamedPipe 调用循环、TinyCC JIT 编译、Capstone 反汇编与截屏。setup 命令自动检测并配置已安装的 AI agent；也以多个可独立使用的 Bun 包提供底层能力。仅支持 Windows x64，附负责任使用免责声明。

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

- 21 工具 stdio MCP server，单文件 exoproc.exe 免 Node/Bun 运行
- 内存读写/模式扫描/Hook/线程劫持/反汇编等 7 类 MCP 工具
- setup 自动检测并配置 8 种 AI agent
- 13 个可独立使用的模块化 Bun 包（bun-winapi、bun-capstone 等）

## 适用场景

- 让 Claude Code 或 Cursor 通过 MCP 工具检查自己拥有或授权的 Windows 进程
- 逆向工程中用 AI 代理辅助反汇编与模式扫描
- 对自有软件做动态分析与运行时插桩

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: **One standalone executable (`exoproc.exe`) that connects AI agents directly to live Windows x64 processes — memory 
> L22: This detects your installed AI agents, registers Exoproc's MCP server, and configures agent instructions. Restart y
> L31: `exoproc setup` automatically detects, backs up, and configures:

## 星数曲线

```mermaid
xychart-beta
    title "woldann/exoproc 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-28"]
    y-axis "stars" 102 --> 105
    line [103, 104, 104]
```

2026-11-29 103 → 2026-12-28 104（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `3091bb601aa2` · [字段定义](../../DATASET.md)*
