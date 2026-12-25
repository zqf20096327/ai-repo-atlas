# Xuepoo/agent-lx-music

⭐ 11 · Rust · MIT · 推送 2026-11-23 · [GitHub](https://github.com/Xuepoo/agent-lx-music) · [官网](https://lx.xuepoo.xyz) · 个人维护 · 中文 README

**给命令行用户的 Rust 音乐播放器，兼容 lx-music 音源并提供 MCP Agent 集成**

用 Rust 编写的命令行音乐播放器，通过 QuickJS（rquickjs）沙箱运行 lx-music 音源解析脚本，以 POSIX setsid 脱钩的后台 mpv 进程承担音频解码与播放。本地 SQLite 缓存歌单、播放历史、收藏与歌词，支持 LRC 歌词导出与封面后缀自动补全，支持 rootless Podman/Docker 部署并直通 PulseAudio/Pipewire。v0.4.0 起内置 stdio MCP 服务器，暴露 18 个工具供支持 MCP 的 LLM Agent 调用。安装依赖系统级 mpv 与 ALSA 库；项目附带免责声明，要求遵守第三方音乐源与版权数据处理条款。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- QuickJS 沙箱运行 lx-music 音源解析脚本
- setsid 脱钩后台 mpv 进程，命令行退出后继续播放
- SQLite 本地缓存歌词/歌单，二次访问零网络请求
- 内置 stdio MCP 服务器，提供 18 个结构化工具

## 适用场景

- 在终端里用 lx-music 音源脚本搜索和播放音乐
- 让支持 MCP 的 LLM Agent 操控播放、检索与曲库管理
- 用 Podman/Docker 容器化部署并直通宿主机音频

## 场景标签

 · 领域:多媒体/音乐工具

## 证据(README 行号)

> L5: 基于 Unix 哲学设计的高性能命令行音乐播放器，由 Rust 强力驱动，完美兼容 lx-music 音源脚本。项目彻底抛弃了臃肿的 Electron 框架，改用高度优化的 QuickJS 沙箱环境运行 JS 解析脚本，并通过脱钩的
> L102: ## Agent 智能集成 (MCP)
> L104: `v0.4.0` 起内置 stdio MCP 服务器，让任意支持 Model Context Protocol 的 LLM Agent（opencode、Claude Desktop 等）直接以结构化工具驱动播放、检索与曲库管理

## 星数曲线

```mermaid
xychart-beta
    title "Xuepoo/agent-lx-music 星数(近 3 点)"
    x-axis ["2026-12-07", "2026-12-13", "2026-12-25"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-07 10 → 2026-12-25 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `e8435361e5d7` · [字段定义](../../DATASET.md)*
