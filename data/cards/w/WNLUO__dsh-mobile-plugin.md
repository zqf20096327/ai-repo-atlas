# WNLUO/dsh-mobile-plugin

⭐ 612 · JavaScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/WNLUO/dsh-mobile-plugin) · [官网](https://ai-hub.wnluo.com) · 个人维护 · 中文 README

**手机远程操控 DeepSeek Harness 的移动端插件**

面向 DeepSeek Harness 的插件加移动 App：手机经中转隧道或局域网直连电脑上的 DSH，完成会话查看与续聊、审批与提问点击、排队插话、Git 操作、文件回传、插件市场管理与模型渠道切换。移动 API 仅开放 `/api/mobile/v1/*` 口子，不暴露 shell 与任意文件写入；会话密钥逐请求加密，中转只转发密文。支持配对码与权限档位（full/approve/readonly）、无头部署、OTA 更新带 Ed25519 签名校验。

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

- relay v2 公网回连与局域网直连多线路自动选路，无需公网 IP
- 审批、提问、排队插话等交互在手机端完成
- deviceKey 派生会话密钥逐请求加密，中转只见密文
- OTA 更新前做 Ed25519 签名校验

## 适用场景

- 出门在外看任务进度并替电脑点审批
- 手机上传文件到电脑工作区继续会话
- 无屏幕服务器上远程管理 DSH

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L17: **这是DeepSeek Harness 的插件。** 装上之后，可以通过网络链接你的 DeepSeek Harness —— 看会话、接着聊、管理文件和工作区，进度实时同步。提高你的生产力，让你摆脱生产环境的束缚。
> L53: 移动 API 只开手机需要的口子（`/api/mobile/v1/*`）—— 不暴露 shell、系统设置与任意文件写入。
> L79: 在 DeepSeek Harness 的 **设置 → 插件** 里搜索并安装 `dsh-mobile-plugin` 进行安装，然后打开 **设置 → 移动端 → 打开配置页面** 做配对。配对二维码、当前监听地址和中转状态都在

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
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `f9f9100f01e0` · [字段定义](../../DATASET.md)*
