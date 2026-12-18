# drscrewdriver/dsh-browser-cdp

⭐ 84 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/drscrewdriver/dsh-browser-cdp) · [官网](https://www.npmjs.com/package/dsh-browser-cdp) · 个人维护 · 中文 README

**让 AI Agent 通过 CDP 接入并操作真实浏览器的 DSH 插件**

面向 DeepSeek Harness 的浏览器插件：内置 ego 兼容 Chromium 运行时，提供 35 个结构化 bcdp_* 工具驱动浏览器，支持 CDP 端点、本机 ego CLI、Tabbit CLI、Lightpanda 等连接目标。带实时观察窗（SSE 推流/截图），支持点击、滚动、中文输入与元素点选引用，并提供登录态按域名导入与磁盘持久化。仅 `bcdp_help` 常驻，其余工具按活动批次解锁以减少 schema 占用。需 DSH 宿主与 Node ≥ 22。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 35 个 bcdp_* 工具，仅 bcdp_help 常驻、其余按批次解锁
- 实时观察窗支持直接点击/滚动/中文输入与元素点选引用进输入框
- 按域名导入 Chrome/Edge/Brave 登录 cookie，配合持久化 Profile 跨重启保留
- 支持 CDP 端点/ego CLI/Tabbit CLI/Lightpanda/obscura/Moli 多类连接目标

## 适用场景

- 让 agent 登录学术站点翻页抓取文献与 PDF
- agent 填表时人在观察窗接管点验证码再交还
- 用 agent 对自家产品做 QA/冒烟测试并回看轨迹
- 观察并随时接管 agent 对 DSH 自身界面的操作

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: > 看得见的 Agent 浏览器（CDP 接入），同时驱动 egolite / Tabbit / Chrome / Edge / Brave / Lightpanda。常驻只有 `bcdp_help`（504 字符，零副作用入口 
> L45: 一款 **CDP 浏览器代理**：内置 **ego 兼容运行时**（供 AI Agent 用的 Chromium，来源与许可逐文件见 THIRD_PARTY_NOTICES.md）接入 DeepSeek Harness，以 **3
> L103: |要求|说明|

## 星数曲线

```mermaid
xychart-beta
    title "drscrewdriver/dsh-browser-cdp 星数(近 20 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 35 --> 88
    line [39, 40, 41, 46, 47, 49, 50, 51, 57, 60, 63, 64, 66, 71, 73, 74, 76, 79, 80, 84]
```

2026-11-19 39 → 2026-12-18 84（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `ca5942c4d854` · [字段定义](../../DATASET.md)*
