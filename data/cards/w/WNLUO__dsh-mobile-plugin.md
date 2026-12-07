# WNLUO/dsh-mobile-plugin

⭐ 756 · JavaScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/WNLUO/dsh-mobile-plugin) · [官网](https://ai-hub.wnluo.com) · 个人维护 · 中文 README

**手机远程操控 DeepSeek Harness 的移动端插件：看会话、发消息、点审批、管文件**

DeepSeek Harness 的插件加 iOS/Android App，通过移动 API（/api/mobile/v1）、relay v2 出站隧道与局域网配对把电脑上的 DSH 会话接到手机：流式查看与继续对话、代点权限审批、Git 操作、文件浏览与上传、插件与模型渠道管理、子代理与定时任务控制。连接不要求公网 IP，配对支持三级权限档位，v2 协议逐请求加密；插件经 DSH 插件市场安装，支持自动更新与 Ed25519 签名校验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 手机端实时流式查看会话、排队插话、代点审批与提问
- relay v2 出站隧道 + 局域网直连等多线路自动选路，无需公网 IP
- 配对权限分 full/approve/readonly 三档，v2 协议逐请求加密
- 远程电脑功能：从另一台电脑打开主机完整 DSH 网页

## 适用场景

- 离开电脑后用手机跟进 AI 任务进度并处理审批
- 在没有公网 IP 的家用网络下远程连接自己的 DSH
- 在无屏服务器上以无头方式部署并远程管理

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L18: **这是DeepSeek Harness 的插件。** 装上之后，可以通过网络链接你的 DeepSeek Harness —— 看会话、接着聊、管理文件和工作区，进度实时同步。提高你的生产力，让你摆脱生产环境的束缚。
> L47: - 连法有好几条，手机自己挨个试、挑能通的那条：经 relay v2 隧道从公网连回来、同一个 Wi-Fi 下走局域网直连，也能用自建穿透的直连地址、IPv6 直连、TCP 直连和点对点直连。

## 星数曲线

```mermaid
xychart-beta
    title "WNLUO/dsh-mobile-plugin 星数(近 7 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 424 --> 786
    line [454, 506, 557, 612, 662, 707, 756]
```

2026-11-30 454 → 2026-12-07 756（+302）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `fe2d7b417bff` · [字段定义](../../DATASET.md)*
