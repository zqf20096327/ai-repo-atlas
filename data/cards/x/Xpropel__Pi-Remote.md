# Xpropel/Pi-Remote

⭐ 342 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/Xpropel/Pi-Remote) · 个人维护 · 中文 README

**在手机/浏览器远程查看与控制 pi 编码代理会话的工具**

通过 pi 官方扩展 API 附加到本地运行的 pi 编码代理会话，不修改 pi 源码、不接管终端；将输出、思考过程、工具调用与 diff 实时镜像到 Web、Android 或 iOS 端，支持远程回答模型提问、批准工具调用、切换模型、查看引用文件与执行命令。架构含本地同步扩展、attach 守护进程、自托管 WebSocket 中继（端到端加密、5 分钟内存文件缓存）与 React 前端。要求先安装 pi（Node >= 22.18），中继凭据本地与查看端分离。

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

- 通过 pi 官方扩展 API 附加会话，实时镜像输出/diff/工具调用
- Web/Android/iOS 多端远程输入，支持 ask_user 问答与工具批准
- 自托管中继，端到端加密，文件缓存仅存内存 5 分钟
- Android 16 Live Updates 与 iOS Dynamic Island 实时活动

## 适用场景

- 在手机上远程查看和介入家里/公司机器上的 pi 编码会话
- 出门时用手机回答模型的提问并批准工具调用
- 多台机器接入一个中继统一管理编码会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L28: Pi-Remote attaches to a running pi session through pi's official extension API. It never modifies pi's source code 
> L30: > **Relationship to pi**: Pi-Remote is a companion tool built for pi, Earendil's terminal coding agent, using pi's 
> L97: |Relay server|`relay/`|Lightweight Node WebSocket relay handling auth, routing, device/session index, and a pure-RA

## 星数曲线

```mermaid
xychart-beta
    title "Xpropel/Pi-Remote 星数(近 11 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-25", "2026-11-28", "2026-12-07", "2026-12-09", "2026-12-12"]
    y-axis "stars" 327 --> 343
    line [328, 330, 331, 330, 333, 334, 336, 338, 339, 340, 342]
```

2026-11-13 328 → 2026-12-12 342（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `9cc93ba58304` · [字段定义](../../DATASET.md)*
