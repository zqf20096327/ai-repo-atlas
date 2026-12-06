# Xpropel/Pi-Remote

⭐ 338 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/Xpropel/Pi-Remote) · 组织维护 · 中文 README

**为 pi 编码 agent 提供手机/浏览器的远程镜像与控制**

通过 pi 的官方扩展 API 挂接到本地运行的 pi 编码 agent 会话，把实时输出、思考、工具调用与 diff 同步到浏览器或 Android/iOS 应用，用户可在手机上回答模型提问、批准工具调用、切换模型、运行命令和启动新会话。架构由本地同步扩展、attach 守护进程、自托管 WebSocket 中继和 React Web/移动 UI 组成，支持 E2EE、Cloudflare Tunnel 和二维码接入。前提是本地先安装 pi（Node >= 22.18），单用户自托管设计，项目自述仍处快速开发阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 实时镜像输出/思考/工具调用/diff，断线后增量追赶
- 远程应答 ask_user 提问与工具批准，含 PTY 交互 shell
- 自托管中继 + 端到端加密，中继不存模型凭据、文件仅 5 分钟内存缓存
- Android Live Updates 与 iOS Dynamic Island 实时活动，6 种语言界面

## 适用场景

- 在手机上远程查看并干预跑在台式机上的 pi 编码会话
- 出门时继续回答 agent 的提问和批准工具调用
- 通过一台中继同时管理多台 Windows/macOS/Linux 主机

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L28: Pi-Remote attaches to a running pi session through pi's official extension API. It never modifies pi's source code 
> L30: > **Relationship to pi**: Pi-Remote is a companion tool built for pi, Earendil's terminal coding agent, using pi's 
> L97: |Relay server|`relay/`|Lightweight Node WebSocket relay handling auth, routing, device/session index, and a pure-RA

## 星数曲线

```mermaid
xychart-beta
    title "Xpropel/Pi-Remote 星数(近 13 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-25", "2026-11-28", "2026-12-06"]
    y-axis "stars" 136 --> 356
    line [154, 197, 321, 327, 328, 330, 331, 330, 333, 334, 336, 338, 338]
```

2026-11-01 154 → 2026-12-06 338（+184）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `333c21d7c84e` · [字段定义](../../DATASET.md)*
