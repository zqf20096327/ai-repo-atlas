# drscrewdriver/dsh-browser-cdp

⭐ 98 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/drscrewdriver/dsh-browser-cdp) · [官网](https://www.npmjs.com/package/dsh-browser-cdp) · 个人维护 · 中文 README

**DSH 插件：让 Agent 通过 CDP 接入真实浏览器并实时可见可接管**

面向 DeepSeek Harness（DSH）的插件，以 35 个结构化 bcdp_* 工具驱动 Chrome/Edge/Brave/ego-lite/Tabbit/Lightpanda 等浏览器，支持远程目标附着与激活、实时视频/截图回传（CDP JPEG / FFmpeg H.264 双后端）、监控窗鼠标直接操作、点选元素引用进对话输入框、验证码检测与下载捕获，并提供登录态按域名导入与磁盘持久化 Profile。仅常驻 bcdp_help 入口，其余工具按活动批次解锁以减少 schema token 占用。安装方式为 dsh plugin GitHub 直装或 dshx 本地 tarball/git URL；宿主 DSH 版本窗口 >=0.1.0-rc.2 <0.4.0-0，Node ≥22。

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

- 35 个 bcdp_* 工具驱动浏览器，仅常驻 bcdp_help（504 字符）其余按批次解锁
- 实时观察窗：SSE 推流 + 点击/滚动/中文输入直操，点选元素以 @"picks/*.json" 引用进输入框
- 登录态按域名导入（兼容 Chrome 127+ App-Bound Encryption）并跨重启持久化
- 支持 CDP 端点、本机 ego CLI、Tabbit CLI、Lightpanda 四类连接目标，有序优先级

## 适用场景

- 让 Agent 登录知网/谷歌学术翻页抓取文献，观察窗内全程可见并随时接管
- Agent 填表卡在验证码时，人工在监控窗接管点击后交还
- 让 Agent 对自家产品做 QA/冒烟测试并回看历史轨迹
- 观察 Agent 操作 DSH 自身界面（会话/设置管理）

## 场景标签

`浏览器自动化` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L13: > 看得见的 Agent 浏览器（CDP 接入），同时驱动 egolite / Tabbit / Chrome / Edge / Brave / Lightpanda。常驻只有 `bcdp_help`（504 字符，零副作用入口 
> L45: 一款 **CDP 浏览器代理**：内置 **ego 兼容运行时**（供 AI Agent 用的 Chromium，来源与许可逐文件见 THIRD_PARTY_NOTICES.md）接入 DeepSeek Harness，以 **3

## 星数曲线

```mermaid
xychart-beta
    title "drscrewdriver/dsh-browser-cdp 星数(近 24 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 43 --> 100
    line [47, 49, 50, 51, 57, 60, 63, 64, 66, 71, 73, 74, 76, 79, 80, 84, 87, 91, 92, 93, 94, 95, 96, 96]
```

2026-11-28 47 → 2026-12-27 96（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `89e6f501d53a` · [字段定义](../../DATASET.md)*
