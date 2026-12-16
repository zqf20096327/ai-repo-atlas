# drscrewdriver/dsh-browser-cdp

⭐ 79 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/drscrewdriver/dsh-browser-cdp) · [官网](https://www.npmjs.com/package/dsh-browser-cdp) · 个人维护 · 中文 README

**让 DSH 上的 Agent 通过 CDP 接入真实浏览器的可视化插件**

面向 DeepSeek Harness（DSH）的浏览器插件，内置 ego 兼容 Chromium 运行时，以 35 个 bcdp_* 结构化工具驱动 Chrome/Edge/Brave/Lightpanda/Tabbit 等浏览器，并提供实时观察窗：SSE/FFmpeg 双后端推流、鼠标直操回传、点选元素引用进对话输入框、验证码提醒。支持按域名导入日常浏览器登录态并落盘持久化。安装走 dsh plugin GitHub 直装或本地 tarball，仅 bcdp_help 常驻以降低 schema token 占用。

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

- 35 个结构化 bcdp_* 工具，按活动批次解锁，仅 bcdp_help 常驻
- 实时观察窗：CDP JPEG / FFmpeg H.264 推流，鼠标点击/滚动/中文输入直操
- 按域名导入 Chrome/Edge/Brave 登录态，导入前自动备份 cookie 库
- 自动探测平台与浏览器，root/Docker/无显示器环境免配置运行

## 适用场景

- 让 Agent 登录知网、谷歌学术抓取文献和数据，全程可视监督
- Agent 填表遇验证码时人工接管后交还
- 用 Agent 对自家产品做 QA/冒烟测试并回看历史轨迹
- 观察 Agent 操作 DSH 自身界面（会话管理、设置）

## 场景标签

`浏览器自动化` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L45: 一款 **CDP 浏览器代理**：内置 **ego 兼容运行时**（供 AI Agent 用的 Chromium，来源与许可逐文件见 THIRD_PARTY_NOTICES.md）接入 DeepSeek Harness，以 **3
> L13: > 看得见的 Agent 浏览器（CDP 接入），同时驱动 egolite / Tabbit / Chrome / Edge / Brave / Lightpanda。常驻只有 `bcdp_help`（504 字符，零副作用入口 

## 星数曲线

```mermaid
xychart-beta
    title "drscrewdriver/dsh-browser-cdp 星数(近 19 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16"]
    y-axis "stars" 35 --> 83
    line [45, 39, 40, 41, 46, 47, 49, 50, 51, 57, 60, 63, 64, 66, 71, 73, 74, 76, 79]
```

2026-11-17 45 → 2026-12-16 79（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `665d5e5e15ed` · [字段定义](../../DATASET.md)*
