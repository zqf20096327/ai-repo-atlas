# drscrewdriver/dsh-browser-cdp

⭐ 96 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/drscrewdriver/dsh-browser-cdp) · [官网](https://www.npmjs.com/package/dsh-browser-cdp) · 个人维护 · 中文 README

**DSH 插件：让 Agent 通过 CDP 驱动真实浏览器并实时可见**

面向 DeepSeek Harness（DSH）的浏览器插件：内置 ego 兼容 Chromium 运行时，注册 35 个 bcdp_* 结构化工具，支持接入 CDP 端点、本机 ego CLI、Tabbit CLI、Lightpanda、obscura、Moli 等连接目标。附带实时观察前端，支持 SSE 推流/截图、鼠标点击滚动回传、点选元素引用进对话输入框、登录 cookie 按域名导入与落盘持久化。工具按活动批次解锁以压缩 schema 占用。提供 GitHub 直装与本地 tarball 安装途径。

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

- 35 个 bcdp_* 工具按活动批次解锁，常驻仅 bcdp_help
- 实时观察窗支持直接点击/滚动/中文输入与元素点选引用
- bcdp_login_import 按域名导入系统浏览器登录 cookie，磁盘持久化 Profile
- 支持 CDP 端点/ego CLI/Tabbit CLI/Lightpanda/obscura/Moli 六类连接目标

## 适用场景

- 让 Agent 登录学术站点翻页抓取文献与 PDF
- Agent 填表遇验证码时人工接管后交还
- 用 Agent 做产品 QA / 冒烟测试并回看操作轨迹
- 观察并接手 Agent 对 DSH 自身界面的操作

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: > 看得见的 Agent 浏览器（CDP 接入），同时驱动 egolite / Tabbit / Chrome / Edge / Brave / Lightpanda。常驻只有 `bcdp_help`（504 字符，零副作用入口 
> L45: 一款 **CDP 浏览器代理**：内置 **ego 兼容运行时**（供 AI Agent 用的 Chromium，来源与许可逐文件见 THIRD_PARTY_NOTICES.md）接入 DeepSeek Harness，以 **3

## 星数曲线

```mermaid
xychart-beta
    title "drscrewdriver/dsh-browser-cdp 星数(近 23 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 43 --> 100
    line [47, 49, 50, 51, 57, 60, 63, 64, 66, 71, 73, 74, 76, 79, 80, 84, 87, 91, 92, 93, 94, 95, 96]
```

2026-11-27 47 → 2026-12-26 96（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `2ca54e71367b` · [字段定义](../../DATASET.md)*
