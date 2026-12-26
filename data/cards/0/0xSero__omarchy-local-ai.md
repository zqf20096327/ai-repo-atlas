# 0xSero/omarchy-local-ai

⭐ 219 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/0xSero/omarchy-local-ai) · [官网](https://local.sybilsolutions.ai) · 个人维护

**Omarchy 面板插件：一键启停本地模型并接入编码 Agent**

面向 Omarchy（Arch 系 Wayland 桌面）用户的顶栏面板插件，本身不运行模型：调用独立的 Local AI 桌面应用，由应用按注册表选择经 GPU 验证的模型、下载权重并在 Docker 中于 127.0.0.1 启动服务，随后可打开 pi/Claude Code/Codex/OpenCode 等编码 Agent 接入。面板仅通过本地 API 读取状态、绘制界面和发送按钮请求，支持 Tailscale 管理多机、用量统计与扩展展示。需 Omarchy 环境、Local AI 应用、用户可访问的 Docker 及 NVIDIA/Intel Arc/AMD GPU（否则 CPU 跑小模型）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 插件不装服务不起容器：仅经 127.0.0.1 与 Local AI 应用通信
- 按 GPU 从注册表选模型，Docker 中启动并开放 API 端点
- 可打开 pi、Claude Code、Codex、OpenCode 接入本地模型
- 默认关闭的匿名用量上报，DO_NOT_TRACK=1 可强制关闭

## 适用场景

- 在 Omarchy 桌面顶栏一键启动/停止本地大模型
- 让 Claude Code 等 Agent 连接本地模型服务
- 通过 Tailscale 在多台机器间共享本地模型

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: The panel is a window onto the Local AI app, which does the work. The app picks a model tested on your GPU from the 
> L94: The plugin holds no model list, starts no containers and stores nothing.

## 星数曲线

```mermaid
xychart-beta
    title "0xSero/omarchy-local-ai 星数(近 19 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 190 --> 221
    line [192, 193, 195, 199, 201, 203, 204, 206, 210, 211, 212, 213, 214, 215, 216, 217, 218, 219, 219]
```

2026-11-27 192 → 2026-12-26 219（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `0e1299e2159f` · [字段定义](../../DATASET.md)*
