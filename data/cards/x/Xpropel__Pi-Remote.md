# Xpropel/Pi-Remote

⭐ 338 · TypeScript · MIT · 推送 2026-11-30 · [GitHub](https://github.com/Xpropel/Pi-Remote) · 个人维护 · 中文 README

**为 pi coding agent 提供浏览器/手机远程镜像与控制**

通过 pi 的官方 extension API 附加到运行中的 pi 会话，将输出、思考过程、工具调用与 diff 实时镜像到浏览器或 Android/iOS 应用；用户可远程回答模型提问、批准工具调用、切换模型、执行命令与启动多机会话。架构由本地同步扩展、attach 守护进程、Node WebSocket 中继与 React Web UI 组成；中继不保存模型凭据，文件缓存仅在内存保留 5 分钟。支持端到端加密房间、QR 加入与 Cloudflare Tunnel。依赖 Node >= 22.18，pi 本体需先安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 pi 官方 extension API 附加，不修改 pi 源码
- Web/Android/iOS 三端实时镜像与远程输入，支持 ask_user 交互与工具审批
- 自托管中继，端到端加密房间，中继无持久文件存储（5 分钟内存缓存）
- 支持 6 种语言界面与多中继配置、QR 扫码加入

## 适用场景

- 在手机上查看并回应家中/服务器上运行的 pi 编码会话
- 外出时远程回答模型的提问与工具批准请求
- 多台 Windows/macOS/Linux 主机接入同一中继统一管理

## 场景标签

 · 领域:开发者工具/编码代理远程控制

## 证据(README 行号)

> L28: Pi-Remote attaches to a running pi session through pi's official extension API. It never modifies pi's source code 
> L30: > **Relationship to pi**: Pi-Remote is a companion tool built for pi, Earendil's terminal coding agent, using pi's 
> L89: |Relay server|`relay/`|Lightweight Node WebSocket relay handling auth, routing, device/session index, and a pure-RA

## 星数曲线

```mermaid
xychart-beta
    title "Xpropel/Pi-Remote 星数(近 13 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-25", "2026-11-28", "2026-12-02"]
    y-axis "stars" 136 --> 356
    line [154, 197, 321, 327, 328, 330, 331, 330, 333, 334, 336, 338, 338]
```

2026-11-01 154 → 2026-12-02 338（+184）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `1f380ab3a0dd` · [字段定义](../../DATASET.md)*
