# offclocklabs/pi-mobile-app

⭐ 8 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/offclocklabs/pi-mobile-app) · 组织维护

**把本地 pi 编码 agent 装进口袋的手机客户端：PWA+APK 走局域网**

为本地 `pi` 编码 agent 提供的移动端接入方案：一个 `pi` 扩展把会话挂到零依赖的 Node.js hub 上，hub 提供 PWA 与 Android APK（Capacitor 7）两个前端。手机与 hub 仅在局域网或私有 VPN（如 Tailscale）内通信，无云端中继、上传或遥测。支持流式查看回复与工具调用、远程应答 pi 对话框、集中审批收件箱、图片/任意文件附件、恢复会话、Git diff 查看、最多三会话同屏，空闲会话自动停启 pi 进程。需 Node.js 22+ 与已安装的 pi。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零依赖 Node.js hub，二维码与配对码连接，无需克隆仓库即可安装
- 集中审批收件箱可远程应答多个会话的 pi 对话框
- 实时查看思考过程、工具调用与真实 Git 变更
- 空闲 5 分钟自动停止 pi 进程，打开会话按需恢复

## 适用场景

- 离开电脑时用手机继续监控和回复 pi 编码会话
- 通过 Tailscale 在外网安全连接家中的开发机
- 在手机上集中处理多个项目的待审批 agent 请求

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L17: **Pi Mobile** puts your local `pi` agent in your pocket. A `pi` extension attaches your sessions to a tiny **zero-d
> L19: Watch replies stream, inspect thinking and tool calls live, answer `pi` dialogs from your phone — individually or f

## 星数曲线

```mermaid
xychart-beta
    title "offclocklabs/pi-mobile-app 星数(近 3 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-24"]
    y-axis "stars" 4 --> 9
    line [5, 8, 8]
```

2026-12-20 5 → 2026-12-24 8（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `00246d19b2c2` · [字段定义](../../DATASET.md)*
