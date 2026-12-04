# WNLUO/dsh-mobile-plugin

⭐ 612 · JavaScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/WNLUO/dsh-mobile-plugin) · [官网](https://ai-hub.wnluo.com) · 个人维护 · 中文 README

**手机远程操控 DeepSeek Harness：看会话、发消息、点审批、管文件**

DeepSeek Harness 的移动端插件，含 iOS/Android App 与装在电脑侧的插件本体，通过移动 API（/api/mobile/v1）与出站中转隧道或局域网直连配对。功能覆盖会话分支与搜索、实时流式回复、审批与提问代点、排队插话、Git 操作、文件上传、插件市场、模型渠道切换、日程与子代理管理。不要求公网 IP，逐请求加密传输，配对可选完整/审批/只读三种权限档位；无头部署文档支持无屏幕服务器场景。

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

- 手机端可查看流式回复、点审批、排队插话、管理 Git 与文件
- relay v2 隧道 + 局域网直连等多条线路自动选路，无需公网 IP
- 逐请求加密（deviceKey 派生会话密钥），中转只转发密文
- 三种配对权限档位：完整/审批/只读，凭据可单独吊销

## 适用场景

- 离开电脑后用手机继续查看和推进 AI 会话任务
- 远程审批电脑上等待确认的权限请求
- 在无公网 IP 的内网环境下从手机安全连接自托管服务

## 场景标签

`AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L17: **这是DeepSeek Harness 的插件。** 装上之后，可以通过网络链接你的 DeepSeek Harness —— 看会话、接着聊、管理文件和工作区，进度实时同步。提高你的生产力，让你摆脱生产环境的束缚。
> L53: 移动 API 只开手机需要的口子（`/api/mobile/v1/*`）—— 不暴露 shell、系统设置与任意文件写入。

## 星数曲线

```mermaid
xychart-beta
    title "WNLUO/dsh-mobile-plugin 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 439 --> 627
    line [454, 506, 557, 612]
```

2026-11-30 454 → 2026-12-04 612（+158）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `67a6643c95a0` · [字段定义](../../DATASET.md)*
