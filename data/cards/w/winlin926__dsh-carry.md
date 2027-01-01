# winlin926/dsh-carry

⭐ 27 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/winlin926/dsh-carry) · [官网](https://awesome-dsh-plugin.com/p/winlin926/dsh-carry/) · 个人维护 · 中文 README

**DSH 远程控制插件：手机扫码跨网络操控电脑上的 AI 会话**

面向 DeepSeek Harness（DSH）用户的远程控制插件：电脑端安装后，手机通过浏览器或 Android 应用扫码配对，即可查看流式回复与工具输出、回答提问、批准工具调用、浏览远程工作区文件并在沙箱中预览。连接方式覆盖局域网直连与公网隧道（Tailscale Funnel / Cloudflare Quick Tunnel / 自建中继），支持双端防休眠、设备指纹校验、即时吊销设备等安全机制。仅电脑端需安装插件，浏览器免安装，Android 需 8.0+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 扫码配对后手机可实时查看流式回复并批准工具调用
- 公网访问支持 Tailscale Funnel、Cloudflare Quick Tunnel 与自建中继多条路由
- 双端防休眠、主机指纹校验、设备即时吊销
- 远程浏览与切换工作区文件夹，沙箱内预览 HTML/XML 文件

## 适用场景

- 离开电脑时在手机上跟进 AI 任务的进展并批准下一步
- 出门前启用远程访问，用蜂窝网络连接家中电脑
- 用手机浏览电脑文件夹并把目录加入工作区
- 多台电脑间切换管理，统一接收后台提醒

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3:  An open-source remote control plugin for DeepSeek Harness (DSH) — continue sessions, approve tool calls, and previe
> L27: dsh plugin --profile default add @winlin926/dsh-carry@latest
> L49: - **Follow tasks live:** Read streaming replies and tool output, answer questions, and approve next steps.

## 星数曲线

```mermaid
xychart-beta
    title "winlin926/dsh-carry 星数(近 8 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1 --> 29
    line [3, 5, 16, 21, 25, 26, 27, 27]
```

2026-11-29 3 → 2027-01-01 27（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `04c0178a003e` · [字段定义](../../DATASET.md)*
