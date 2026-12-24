# vercel-labs/screen-relay

⭐ 556 · C++ · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/vercel-labs/screen-relay) · [官网](https://screen-relay.dev) · 组织维护

**供人和 AI agent 观看与控制桌面的低延迟流式工具**

在 Linux 虚拟机/沙箱/容器中启动桌面，或接入 Mac 显示器与 Windows 登录桌面，将画面以 H.264 编码推送到浏览器，并附带桌面音频。agent 通过 CLI、Node SDK 或 HTTP/WebSocket API 逐条命令控制同一桌面：截图、点击、输入后再截图验证结果。提供单输入所有者机制、token 与一次性 join 票据、只读限时分享链接等访问控制，支持 X11 与 Wayland 后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- H.264 编码的浏览器观看流（WebCodecs）与 shell 截图/点击/输入控制
- CLI、Node SDK、HTTP/WebSocket API 访问同一会话
- 内置与版本匹配的 agent skills，支持 AGENTS.md 接入
- token 保护、一次性 join 票据与 10 分钟过期的只读分享链接

## 适用场景

- 让 AI agent 逐步截图并操作桌面完成任务
- 在浏览器中远程查看虚拟机或本机桌面
- 生成限时只读链接向他人展示桌面

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Desktop streaming and control for humans and AI agents: watch a desktop in a browser, and click, type, and take scre
> L9: screen-relay starts a desktop on a Linux VM, sandbox, or container, or attaches to the display of a Mac or the signe

## 星数曲线

```mermaid
xychart-beta
    title "vercel-labs/screen-relay 星数(近 24 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 367 --> 572
    line [384, 428, 439, 444, 450, 457, 467, 477, 478, 487, 493, 496, 505, 532, 538, 540, 545, 547, 550, 551, 552, 553, 555, 555]
```

2026-11-25 384 → 2026-12-24 555（+171）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `45ba443bd5b0` · [字段定义](../../DATASET.md)*
