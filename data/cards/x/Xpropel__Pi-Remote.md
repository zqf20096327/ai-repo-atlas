# Xpropel/Pi-Remote

⭐ 350 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Xpropel/Pi-Remote) · 组织维护 · 中文 README

**在浏览器/手机上远程查看并控制 pi 编码 agent 会话**

Pi-Remote 通过 pi 的官方扩展 API 附加到正在运行的 pi 编码 agent 会话，不修改 pi 源码、不接管终端，将输出、思考、工具调用与 diff 实时镜像到 Web、Android 或 iOS 端。用户可在远端回答模型提问、批准工具调用、切换模型、执行命令与启动会话；流量经自托管 relay 中继并端到端加密，文件预览存于 5 分钟内存缓存。要求本机先安装 pi（Node.js 22.18+），移动端提供 Capacitor 原生应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 pi 官方扩展 API 附加会话，实时镜像输出、思考与 diff
- Web/Android/iOS 多端远端输入：回答提问、批准工具、切模型、执行命令
- 自托管 relay 端到端加密，支持多机多设备接入与 QR 配对
- 统一云端语音转文字（DashScope/DeepSeek ASR/自定义 provider）与按键说话

## 适用场景

- 在手机上查看和回应编码 agent 的运行提问
- 同时管理多台机器上运行的 pi 会话
- 离开工位时通过浏览器继续批准工具调用与发送指令

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L30: Pi-Remote attaches to a running pi session through pi's official extension API. It never modifies pi's source code 
> L32: > **Relationship to pi**: Pi-Remote is a companion tool built for pi, Earendil's terminal coding agent, using pi's 
> L97: |Sync extension|`extension/src/` → `extension/pi-remote-sync.ts`|Runs inside the local `pi` process. Streams sessio

## 星数曲线

```mermaid
xychart-beta
    title "Xpropel/Pi-Remote 星数(近 13 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-27", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 337 --> 351
    line [338, 339, 340, 342, 343, 341, 342, 343, 345, 347, 349, 350, 350]
```

2026-12-03 338 → 2027-01-02 350（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `72bf4b9d88c5` · [字段定义](../../DATASET.md)*
