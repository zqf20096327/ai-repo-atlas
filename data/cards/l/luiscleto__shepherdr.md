# luiscleto/shepherdr

⭐ 27 · Go · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/luiscleto/shepherdr) · 个人维护

**手机友好网页界面：监控 Herdr agent、收通知、开终端、传文件**

面向 Herdr 的手机端 Web 管理界面：以状态标记（working/blocked/idle/done/unknown）区分各 agent 终端，支持读取终端输出、发送按键与文本、附加文件、推送 blocked/done 等浏览器通知，agent 可通过 `shepherdr share` 回传文件供预览下载。安全机制依赖 passkey 设备信任与 loopback/Tailscale 私网暴露，无账号系统。以 Go 二进制发布，依赖本机运行的 Herdr 0.9.0+ 或 Herdr 桌面应用，macOS 构建未签名，通知为尽力送达不保证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个终端标记 working/blocked/idle/done/unknown，agent 需要介入时推送通知
- 手机端读取终端、发送按键与快捷键、附加照片和文件
- agent 运行 `shepherdr share` 即可将文件共享到手机预览/下载/删除
- passkey 设备信任机制，默认仅 loopback 与 tailnet 可达

## 适用场景

- 在手机上监控多个 coding agent，及时找到被阻塞的那个
- 外出时通过私网打开 agent 终端发送指令或补充文件
- 让 agent 把生成的截图/文件共享回手机查看

## 场景标签

 · 领域:开发者工具/agent 管理界面

## 证据(README 行号)

> L13: **herdr, from your phone.**
> L15: - **never hunt for the stuck one** — every terminal is marked working, blocked, idle, done, or unknown. when an age
> L26: Shepherdr needs Herdr 0.9.0 or later, or the Herdr desktop app, running locally under the same OS account, with `he

## 星数曲线

```mermaid
xychart-beta
    title "luiscleto/shepherdr 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-11-27", "2026-12-07", "2026-12-20"]
    y-axis "stars" 22 --> 28
    line [23, 24, 25, 26, 27, 27]
```

2026-11-21 23 → 2026-12-20 27（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ec4e75286f68` · [字段定义](../../DATASET.md)*
