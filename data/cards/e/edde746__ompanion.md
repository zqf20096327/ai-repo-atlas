# edde746/ompanion

⭐ 14 · TypeScript · GPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/edde746/ompanion) · [官网](https://ompanion.app) · 个人维护

**omp 编码 agent 的跨平台 GUI 客户端，支持本地与 SSH/Tailscale 远程**

为 oh-my-pi（omp）编码 agent 提供图形客户端，覆盖 macOS、Windows、Linux、iOS、Android 五端，一份 Web UI 加 Go 核心。连接本机、SSH 主机、跳板链与 Tailscale 对端，主机上无需常驻守护进程；会话在机器上分离运行，断线后重连续跑。功能含流式转录、工具审批卡片、会话树与分支、多设备同会话、端到端加密推送通知、MCP/插件/技能管理。要求所连机器装有 omp 18.3.1+，应用可代为安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 连接本机、SSH 主机、跳板链与 Tailscale 对端，主机无守护进程
- 会话分离运行：断线/锁屏/关应用不中断回合，重连后追赶进度
- 多设备同会话实时同步，端到端加密推送通知
- 管理 omp 的 providers、MCP 服务器、插件与 skills

## 适用场景

- 在手机上查看并操控家里或服务器上运行的编码 agent 会话
- 通过 SSH/Tailscale 管理多台机器上的 omp 会话与用量
- 需要带工具审批、diff 与会话分支的图形化 agent 界面

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L4: A GUI client for omp, the oh-my-pi coding agent, on this computer and on remote machines over SSH, jump hosts and Ta
> L76: - No daemon: the app runs stock omp and uploads a small companion extension for what omp's RPC lacks
> L99: - Providers: OAuth login (the callback port is forwarded from remote machines), API keys, logout, and pinning an ac

## 星数曲线

```mermaid
xychart-beta
    title "edde746/ompanion 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-31", "2027-01-02"]
    y-axis "stars" 11 --> 15
    line [12, 13, 14, 14]
```

2026-12-04 12 → 2027-01-02 14（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `dfd55110c06a` · [字段定义](../../DATASET.md)*
