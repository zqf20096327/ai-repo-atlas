# psyb0t/docker-reverse-engineer-anything

⭐ 13 · TypeScript · WTFPL · 推送 2026-11-27 · [GitHub](https://github.com/psyb0t/docker-reverse-engineer-anything) · 个人维护

**把 APK 逆向工具打包为 Docker 镜像，供 AI Agent 经 MCP 调用**

morluto/rea（rea-agents npm 包）的非官方 Docker 封装：镜像内预装 REA 6.4.0（170 个 MCP 工具）、OpenJDK 21、jadx-headless-mcp、Apktool 3.0.3、adb 与 Node.js 24，支持 linux/amd64 与 arm64，免去上游要求用户自装 JDK/JADX/Apktool 的步骤。暴露三种运行方式：默认的 Streamable HTTP MCP 端点（8080 端口，bearer token 鉴权）、stdio MCP、以及 REA CLI。Ghidra 原生反编译不在镜像内，通过 REA_INSTALL=ghidra 首次启动拉取并校验 SHA-256（仅 amd64）。README 明确容器本身不做权限检查，安全靠容器边界与加固标志。仓库代码 WTFPL 许可，REA 本体 MIT。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | WTFPL |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 镜像内置 170 个 MCP 工具与 JDK/JADX/Apktool/adb，APK 分析开箱即用
- 三种运行模式：HTTP MCP bridge（token 鉴权）、stdio MCP、REA CLI
- Ghidra 按需安装并做固定 SHA-256 校验，另支持自带 IDA/JEB
- 提供 Claude Code/Codex/OpenClaw 的 agent skill 与 OpenClaw 插件

## 适用场景

- 让 AI Agent 反编译 APK 并追踪引用、读取资源
- 免手工安装 JDK/JADX/Apktool，用 Docker 一条命令起逆向环境
- 通过 adb 与真实设备交互做动态分析
- 分析 Electron 包、.NET 程序集、Go/Rust 二进制

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L8: REA (Reverse Engineer Anything) in a Docker image, with everything it needs to tear apart Android APKs already insid
> L10: REA is morluto's MCP server and CLI that lets an AI agent inspect software it has no source for: decompile APKs, tr
> L41: |`bridge`|Default. Streamable HTTP MCP on port 8080 at `/mcp`, bearer token required.|

## 星数曲线

```mermaid
xychart-beta
    title "psyb0t/docker-reverse-engineer-anything 星数(近 7 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2027-01-02"]
    y-axis "stars" 7 --> 14
    line [8, 9, 10, 11, 12, 13, 13]
```

2026-11-30 8 → 2027-01-02 13（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ed623090a245` · [字段定义](../../DATASET.md)*
