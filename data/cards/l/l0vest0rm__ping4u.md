# l0vest0rm/ping4u

⭐ 19 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/l0vest0rm/ping4u) · [官网](https://ping4u.cc) · 个人维护 · 中文 README

**面向海外 AI 用户的订阅/API 比价与网络自检工具集**

仓库由三部分组成：一是持续巡检的海外 AI 订阅与 API 中转站比价数据（43 家渠道倍率快照、190+ 国家官方订阅价、免费额度汇总，数据以 CC-BY-4.0 发布并提供官网 JSON 快照）；二是开源只读诊断工具，包括 Shell 自检脚本与 Rust CLI，检测 WebRTC/DNS 泄漏、IPv6 Happy Eyeballs 与出口 IP 属性，附 Clash/Surge 分流规则与防封排错文档；三是免费的 Ping4U Desktop（Rust + GPUI），在一个工作区管理 6 个本地 Agent CLI，复用本机配置，支持手机经 WebRTC 加密远程续接。桌面端二进制闭源免费分发。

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

- 43 家 API 中转站倍率巡检快照与真实成本换算公式
- 只读网络自检脚本与零依赖 Rust CLI（cargo 安装）
- 单工作区管理 Claude Code/Codex/OpenCode 等 6 个本地 Agent
- 手机端经 WebRTC DTLS + Ed25519 信令远程续接桌面会话

## 适用场景

- 挑选海外 AI 订阅或中转站前核对含手续费的全包价
- 遇到 Region not supported/403 封号报错时排查网络出口
- 在手机上远程追问和操作电脑上的本地 Agent 会话
- 为 Clash/Surge 配置 AI 服务的分流规则

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L85: 除比价与防封工具外，我们也维护免费的跨端多 Agent 工作台 **Ping4U Desktop**（桌面端基于 **Rust + GPUI** 原生渲染，支持配对 iOS / Android 手机通过加密 **WebRTC DT
> L87: - **在一个工作区管理 6 大本地 Agent**：支持 Claude Code、Codex、OpenCode、Pi、WorkBuddy、DeepSeek Harness，直接复用本机官方 CLI/App 原生配置、登录态、MC

## 星数曲线

```mermaid
xychart-beta
    title "l0vest0rm/ping4u 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-12-24 19 → 2026-12-25 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `95f33756d35a` · [字段定义](../../DATASET.md)*
