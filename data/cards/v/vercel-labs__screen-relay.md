# vercel-labs/screen-relay

⭐ 493 · C++ · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/vercel-labs/screen-relay) · [官网](https://screen-relay.dev) · 组织维护

**面向人类与 AI Agent 的低延迟桌面流送与控制工具**

screen-relay 在 Linux VM/沙箱/容器中启动桌面，或接入 Mac 显示器与 Windows 已登录桌面，以 H.264 流送至浏览器，并提供截图、点击、输入等 shell 控制命令。CLI、Node SDK 与 HTTP/WebSocket API 访问同一会话。要求 Node 22+，`screen-relay install` 在本机安装系统包并构建引擎；会话默认仅监听 loopback，远程访问需 token，同一时刻只有一个输入控制者。CLI 内置面向 Agent 的 skills 与 JSON 输出。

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

- CLI、Node SDK 与 HTTP/WebSocket API 访问同一会话
- 以 H.264 WebCodecs 在浏览器中观看桌面，慢链路下自动降低码率
- CLI 内置与版本匹配的 agent skills（skills get core）
- 每个命令支持 --json 输出，错误携带 reason

## 适用场景

- 让 AI Agent 通过截图-操作-再截图的循环控制桌面
- 在浏览器中远程观看 VM 或沙箱内的桌面
- 从 shell 对远端桌面执行截图、点击、键入操作

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Desktop streaming and control for humans and AI agents: watch a desktop in a browser, and click, type, and take scre
> L9: screen-relay starts a desktop on a Linux VM, sandbox, or container, or attaches to the display of a Mac or the signe

## 星数曲线

```mermaid
xychart-beta
    title "vercel-labs/screen-relay 星数(近 15 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 188 --> 520
    line [215, 289, 334, 357, 384, 428, 439, 444, 450, 457, 467, 477, 478, 487, 493]
```

2026-11-20 215 → 2026-12-06 493（+278）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `fe2f884259d8` · [字段定义](../../DATASET.md)*
