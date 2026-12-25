# anthropics/sandbox-runtime

⭐ 8,311 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/anthropics/sandbox-runtime) · 组织维护

**给 AI agent/MCP 进程加文件与网络沙箱的 CLI 与库**

Anthropic 出品的 OS 级沙箱工具，无需容器即可对任意进程（agent、本地 MCP 服务器、bash 命令）施加文件系统与网络限制。macOS 用 sandbox-exec 动态生成 Seatbelt 配置，Linux 用 bubblewrap 加网络命名空间隔离，Windows 用专用本地账户加 WFP 过滤；所有流量经宿主上的 HTTP/SOCKS5 代理按域名白名单管控。默认最小权限：无网络、仅白名单写路径。支持 CLI、TypeScript 库两种形态，另提供 `srt proxy` 独立代理模式与运行中热更新配置的 `--control-fd` 通道。当前为 beta 研究预览，API 与配置格式可能变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- OS 级沙箱原语（Seatbelt/bubblewrap/WFP），无需容器
- 默认拒绝网络与写访问的 secure-by-default 配置模型
- 可沙箱化 MCP 服务器并按路径/域名细粒度授权
- 支持 CLI、TypeScript 库与独立代理（srt proxy）三种用法

## 适用场景

- 为 Claude Code 等 agent 的 bash 命令加网络与文件边界
- 限制本地 MCP 服务器的可读/可写路径
- 在不受信任进程运行时动态更新网络白名单

## 场景标签

 · 领域:安全/agent 基础设施

## 证据(README 行号)

> L5: `srt` uses native OS sandboxing primitives (`sandbox-exec` on macOS, `bubblewrap` on Linux) and proxy-based network 
> L9: > The Sandbox Runtime is a research preview developed for Claude Code to enable safer AI agents. It's being made ava

## 星数曲线

```mermaid
xychart-beta
    title "anthropics/sandbox-runtime 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 7171 --> 8414
    line [7274, 7288, 7304, 7322, 7327, 7346, 7370, 7390, 7406, 7416, 7427, 7440, 7469, 7482, 7492, 7502, 7509, 7537, 7548, 7562, 7580, 7595, 7609, 7626, 7641, 7892, 8311]
```

2026-11-26 7,274 → 2026-12-25 8,311（+1,037）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `75eb318b208d` · [字段定义](../../DATASET.md)*
