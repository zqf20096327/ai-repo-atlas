# luiscleto/shepherdr

⭐ 27 · Go · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/luiscleto/shepherdr) · 个人维护

**手机友好的 Herdr Web 界面：监控 agent、收通知、开终端、传文件**

面向在本地运行 Herdr 的开发者的手机端 Web 界面：按 working/blocked/idle/done 标注每个 agent 终端状态，推送 blocked/done 等通知，可在手机上读取终端输出、发送按键与斜杠命令、附加照片和文件给 agent，agent 也可用 `shepherdr share` 回传文件。依赖 Herdr 0.9.0+ 或 Herdr 桌面应用在同 OS 账户下运行，需 Tailscale Serve 提供私有 HTTPS 地址。安全机制为 passkey 设备信任与 loopback/tailnet 访问，无账号无密码；通知为 best effort，无送达保证。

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

- 终端状态标注与点击直达对应 agent 终端
- 针对 claude code/codex/gemini 等运行中的 agent 提供专属快捷键行
- passkey 设备信任与 loopback/tailnet 私有部署
- 双向文件传输：附加文件给 agent、agent 用 shepherdr share 回传

## 适用场景

- 手机上监控多个并行运行的 coding agent，及时发现卡住的那个
- 外出时向 agent 发送文本/快捷键并附上截图或文件
- 在私有网络内安全地远程查看 agent 终端与回传文件

## 场景标签

 · 领域:开发者工具/AI agent 运维

## 证据(README 行号)

> L13: **herdr, from your phone.**
> L16: - **open the exact terminal** — read it, send text or shortcuts, and attach files while an agent is there. shepherd
> L27: Shepherdr needs Herdr 0.9.0 or later, or the Herdr desktop app, running locally under the same OS account, with `he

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d116e68bb098` · [字段定义](../../DATASET.md)*
