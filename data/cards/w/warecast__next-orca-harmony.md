# warecast/next-orca-harmony

⭐ 11 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/warecast/next-orca-harmony) · [官网](https://podpilot.cn) · 个人维护 · 中文 README

**鸿蒙 NEXT 上的远程终端与 AI 智能体管理客户端**

面向 HarmonyOS 6.0+（API 20）手机与平板的多协议开源客户端，本地优先接入远程主机上运行的终端与 AI 智能体：内置 Orca、Herdr（SSH/tsnet）与 tmux（tmux -C 控制模式）后端，并通过统一协议契约与 OSC 7501 观察器扩展 Rex 等后端。提供统一收件箱、桌面服务卡片、动态与一键审批、多主机会话、语音听写、离线队列与加密直连（Tailscale/Headscale 组网）。所有命令与智能体任务均在已配对的桌面端或远程主机执行，客户端不内置本地 Shell 或公网模型推理。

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

- 多协议统一接入：Orca / Herdr / tmux 后端，可扩展 Rex 等协议
- 统一收件箱与桌面卡片（2×2/2×4/4×4）聚合多后端状态并一键审批
- SSH 密钥直连、Tailscale/Headscale 内置组网、断线本地消息队列
- 接入 ArkUI/NotificationKit/CoreSpeechKit 等鸿蒙系统 Kit

## 适用场景

- 在鸿蒙手机或平板上管理远程主机中的终端会话与 AI 智能体任务
- 通过桌面卡片查看智能体动态并快捷回复或撤销
- 局域网或 Tailscale 组网下加密直连个人工作站
- 断网时离线排队消息，重连后继续发送

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: **远程终端与智能体管理 · 本地优先多协议鸿蒙客户端**
> L9: > **PodPilot** 是支持多协议的独立开源鸿蒙（HarmonyOS NEXT）客户端，当前内置 **Orca**（基于 MIT 协议的开源项目 `stablyai/orca`）、**Herdr**（SSH / `tsnet
> L111: 1. **远程客户端架构**：所有代码执行、终端命令与智能体任务均运行在已配对的个人桌面端或远程主机（Orca / Herdr / Rex / tmux / SSH 等）上，客户端不内置本地 Shell 或公网大模型推理服务。

## 星数曲线

```mermaid
xychart-beta
    title "warecast/next-orca-harmony 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-31 11 → 2027-01-02 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `183ca28ed7ae` · [字段定义](../../DATASET.md)*
