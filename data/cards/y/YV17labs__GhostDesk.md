# YV17labs/GhostDesk

⭐ 161 · Rust · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/YV17labs/GhostDesk) · [官网](https://www.yv17labs.com) · 组织维护

**给 AI agent 一整套可操控虚拟桌面的 MCP 服务器**

一个 MCP 服务器，使 LLM agent 能够在沙箱虚拟桌面（Linux 容器）或宿主机（macOS/Windows 原生二进制文件）上查看屏幕、移动鼠标、输入键盘命令、启动应用并运行 Shell 命令。通过 14 个 MCP 工具暴露：截图（WebP/PNG）、七个鼠标/键盘输入工具、剪贴板读写，以及应用列表/启动功能，且启动受白名单限制。Linux 容器运行方式为 Docker 一键启动并预装 Firefox 等应用；macOS/Windows 通过原生二进制文件驱动真实桌面，无沙箱隔离。支持基于 Streamable HTTP 的 MCP 协议，兼容任何 MCP 客户端。要求推理模型具备视觉能力、工具调用、MCP 客户端及 WebP 解码功能。许可证为 FSL-1.1-ALv2，需 Rust 1.100+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 14 个 MCP 工具覆盖截屏、鼠标键盘输入、剪贴板与应用启动
- Linux 容器提供每 agent 一个的一次性沙箱桌面；macOS/Windows 原生驱动真实桌面
- 坐标以最近一次截图的像素偏移为准，支持 region 参数与屏幕稳定等待
- app_launch 仅接受 app_list 白名单内的命令且不接受参数

## 适用场景

- 让 agent 在浏览器或遗留软件中自动完成 UI 操作
- 以单条提示词演示 agent 打开浏览器并汇报新闻标题
- 为每个 agent 分配独立的沙箱桌面执行桌面任务
- 在本地模型环境下驱动桌面自动化而不暴露屏幕截图

## 场景标签

`浏览器自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10:  An MCP server that lets LLM agents see the screen, move the mouse, type on the keyboard, launch apps, and run shel
> L177: Fourteen tools, named `verb_noun`, and this is the whole surface — no hidden

## 星数曲线

```mermaid
xychart-beta
    title "YV17labs/GhostDesk 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-11-27", "2026-12-05", "2026-12-22"]
    y-axis "stars" 158 --> 162
    line [159, 160, 161, 161]
```

2026-11-23 159 → 2026-12-22 161（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `b7fa5c7a1cf0` · [字段定义](../../DATASET.md)*
