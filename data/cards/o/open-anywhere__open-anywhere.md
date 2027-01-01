# open-anywhere/open-anywhere

⭐ 15 · Go · 推送 2026-11-05 · [GitHub](https://github.com/open-anywhere/open-anywhere) · [官网](https://www.bilibili.com/video/BV1AznU6YELm/) · 组织维护 · 中文 README

**一句话让云端 Agent 生成 Web 应用并投到电视、语音操作**

Go 编写的系统：用户一句话描述需求，云端编码 Agent 在隔离环境中生成可运行 Web 应用，经 Render 组件用 DLNA（MPEG-TS）投到电视/投影，语音经 MCP 工具继续操作运行中的应用。生成应用以 OpenAPI 声明操作，控制面只保留读操作表、发请求两个通用工具。语音入口当前为模拟灵矽硬件的本地程序。前置依赖 Node.js 20、Chromium、FFmpeg、lsof，通过复制示例配置并 go build/go run 启动。README 含按场定价的商业规划，付费与复购尚未验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 云端 Agent 在隔离环境生成应用并自测，产出可运行应用包
- 生成应用以 OpenAPI 声明操作，控制面提供稳定 MCP 工具实现语音运行时操作
- DLNA（MPEG-TS）投屏，SSDP 发现电视，AirPlay 为后续扩展
- 现场语音入口由本地程序模拟灵矽硬件，按同一设备协议接入

## 适用场景

- 家庭或朋友聚会时一句话生成知识竞赛等互动应用投到电视
- 民宿、轰趴馆、桌游店按场次为客人生成活动大屏应用
- 做饭、陪聊、亲子阅读等场景按需生成应用并语音翻页/提问

## 场景标签

`代码生成` `语音 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: **Open Anywhere** 让人用一句话描述此刻的需要，由云端编码 Agent 当场生成一个可运行的 Web 应用，投到身边的屏幕上，并继续用语音操作它：
> L83: |创造应用|在隔离环境里写页面、写接口、写 OpenAPI，自测通过后产出可运行的应用包|

## 星数曲线

```mermaid
xychart-beta
    title "open-anywhere/open-anywhere 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-03 15 → 2027-01-01 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `943401bd9763` · [字段定义](../../DATASET.md)*
