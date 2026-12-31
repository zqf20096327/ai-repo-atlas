# woldann/exoproc

⭐ 104 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/woldann/exoproc) · 个人维护

**将 AI agent 接入 Windows x64 进程内存与插桩的 MCP 工具**

单一可执行文件 exoproc.exe，通过 MCP server（21 个工具，stdio）让 AI agent 直接操作实时 Windows x64 进程：内存读写与模式扫描、MinHook detour 与实时 JS hook、线程劫持（nthread）、NamedPipe 调用循环、TinyCC JIT 编译、Capstone 反汇编及桌面截图。setup 命令自动检测并配置已安装的 AI agent；各功能拆为独立 Bun/TypeScript 包可单独使用。仅支持 Windows x64，使用独立可执行文件无需 Node.js/Bun，也可从源码构建。附负责任使用声明，仅限自有或授权环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 21 个 MCP 工具覆盖进程、内存读写/扫描、hook、JIT 编译与反汇编
- setup 自动检测并配置 Claude Code/Cursor/Windsurf 等 8 种 AI agent
- 模块化包可脱离 CLI/MCP 单独使用
- 附基准数据：attach 延迟 p50 14.4ms，目标进程零额外 DLL/运行时注入

## 适用场景

- 让 AI agent 辅助分析自有软件的运行时内存与执行流
- 对授权的 Windows 进程做动态插桩与 hook 实验
- 通过 AI 对话执行反汇编与模式扫描

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: **One standalone executable (`exoproc.exe`) that connects AI agents directly to live Windows x64 processes — memory 
> L22: This detects your installed AI agents, registers Exoproc's MCP server, and configures agent instructions. Restart y
> L73: |`exoproc`|Standalone CLI, AOT binary (`exoproc.exe`), and 21-tool stdio MCP server|

## 星数曲线

```mermaid
xychart-beta
    title "woldann/exoproc 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 103 --> 105
    line [104, 104]
```

2026-12-02 104 → 2026-12-31 104（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `3a79cd0cf7ee` · [字段定义](../../DATASET.md)*
