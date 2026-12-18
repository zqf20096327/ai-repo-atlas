# vercel-labs/screen-relay

⭐ 550 · C++ · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/vercel-labs/screen-relay) · [官网](https://screen-relay.dev) · 组织维护

**供人类与 AI agent 低延迟观看和操控桌面的流式工具**

在 Linux VM/沙箱/容器中启动桌面，或接管 Mac 显示器与 Windows 已登录桌面，以 H.264 编码推流到浏览器，并流式传输桌面音频。控制端提供 CLI、Node SDK 与 HTTP/WebSocket API 三种入口，agent 可逐步执行截图—点击/键入—再截图的闭环操作；CLI 内置随版本发布的 agent skills，命令支持 --json 输出。要求 Node 22+，引擎在本机构建；会话默认监听 loopback，--public 时生成 token，输入权同一时刻仅归一方。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- CLI、Node SDK、HTTP/WebSocket API 三个入口访问同一会话
- H.264 WebCodecs 浏览器观看，最高 120 fps，慢链路自动降低码率
- 内置 agent skills（core/专用技能），命令输出 JSON 并给出下一步命令
- X11 与 Wayland 双后端，Linux/macOS/Windows 三平台引擎

## 适用场景

- 让 AI agent 通过截图与点击闭环操作远程桌面
- 在浏览器中观看 Linux VM、沙箱或容器的桌面
- 从 shell 对 Mac/Windows 已登录桌面做截图、键入与点击
- 多人观看时通过 Take control/Release control 转移输入权

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Desktop streaming and control for humans and AI agents: watch a desktop in a browser, and click, type, and take scre
> L9: screen-relay starts a desktop on a Linux VM, sandbox, or container, or attaches to the display of a Mac or the signe

## 星数曲线

```mermaid
xychart-beta
    title "vercel-labs/screen-relay 星数(近 23 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 182 --> 583
    line [215, 289, 334, 357, 384, 428, 439, 444, 450, 457, 467, 477, 478, 487, 493, 496, 505, 532, 538, 540, 545, 547, 550]
```

2026-11-20 215 → 2026-12-18 550（+335）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `70501e58f47f` · [字段定义](../../DATASET.md)*
