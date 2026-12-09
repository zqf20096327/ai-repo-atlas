# WNLUO/dsh-mobile-plugin

⭐ 815 · JavaScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/WNLUO/dsh-mobile-plugin) · [官网](https://ai-hub.wnluo.com) · 个人维护 · 中文 README

**手机远程操控 DeepSeek Harness 的插件与移动客户端**

DeepSeek Harness 的移动端插件与 iOS/Android 客户端：手机经 relay v2 公网隧道、局域网直连等多条线路连到用户自建的 DSH 主机，可看会话、流式读取回复、点审批与提问、排队插话、管理插件与模型渠道、查看 Git 状态与传文件。移动 API 只开放 /api/mobile/v1/*，不暴露 shell 与任意文件写入；会话密钥逐请求加密，中转只转发密文。配对按完整档授权，撤销需解绑设备；支持无头服务器部署与 Ed25519 签名的 OTA 更新校验。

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

- 多条连接线路自动选路：relay v2 隧道、局域网直连、IPv6/TCP/点对点直连
- 手机可点审批、排队插话、管理插件与模型渠道、操作 Git
- 移动 API 仅开放 /api/mobile/v1/*，不暴露 shell 与任意文件写入
- 移动协议 v2 逐请求加密，中转只转发密文

## 适用场景

- 离开电脑后查看 AI 任务进度并继续对话
- 手机上处理 Harness 弹出的权限审批
- 在无公网 IP 的环境下远程连回家里电脑上的 DSH

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L18: **这是DeepSeek Harness 的插件。** 装上之后，可以通过网络链接你的 DeepSeek Harness —— 看会话、接着聊、管理文件和工作区，进度实时同步。提高你的生产力，让你摆脱生产环境的束缚。
> L47: - 连法有好几条，手机自己挨个试、挑能通的那条：经 relay v2 隧道从公网连回来、同一个 Wi-Fi 下走局域网直连，也能用自建穿透的直连地址、IPv6 直连、TCP 直连和点对点直连。

## 星数曲线

```mermaid
xychart-beta
    title "WNLUO/dsh-mobile-plugin 星数(近 8 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09"]
    y-axis "stars" 418 --> 851
    line [454, 506, 557, 612, 662, 707, 756, 815]
```

2026-11-30 454 → 2026-12-09 815（+361）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `f6726867dfb3` · [字段定义](../../DATASET.md)*
