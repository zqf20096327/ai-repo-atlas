# vercel-labs/screen-relay

⭐ 551 · C++ · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/vercel-labs/screen-relay) · [官网](https://screen-relay.dev) · 组织维护

**面向人类与 AI agent 的低延迟桌面流与远程控制工具**

在 Linux VM/沙箱/容器中启动桌面，或接管 macOS/Windows 已登录桌面，编码为 H.264 推流到浏览器观看，同时提供音频流。Agent 通过 CLI、Node SDK 或 HTTP/WebSocket API 逐条命令控制同一桌面：截图、点击、输入后再截图确认结果。默认仅监听 loopback，公开访问需携带 token；同一时刻只有一个输入控制者，可转移或释放控制权。CLI 自带随版本更新的 agent skills。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- CLI / Node SDK / HTTP+WebSocket API 三种方式接入同一会话
- 内置 `skills` 命令分发 agent 使用技能（core 等）
- 输入所有权机制：单控制者、view-only 查看、Take/Release control
- 支持 X11/Wayland 后端，慢速链路自动降低码率

## 适用场景

- 让 AI agent 逐命令操作桌面并用截图核验结果
- 在浏览器里观看远程 VM 或本机桌面的实时画面
- 本地 CLI 仅作客户端控制另一台机器上的会话

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Desktop streaming and control for humans and AI agents: watch a desktop in a browser, and click, type, and take scre
> L9: screen-relay starts a desktop on a Linux VM, sandbox, or container, or attaches to the display of a Mac or the signe
> L48: ## For AI agents

## 星数曲线

```mermaid
xychart-beta
    title "vercel-labs/screen-relay 星数(近 24 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 182 --> 584
    line [215, 289, 334, 357, 384, 428, 439, 444, 450, 457, 467, 477, 478, 487, 493, 496, 505, 532, 538, 540, 545, 547, 550, 551]
```

2026-11-20 215 → 2026-12-19 551（+336）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `b9d141cc5f8d` · [字段定义](../../DATASET.md)*
