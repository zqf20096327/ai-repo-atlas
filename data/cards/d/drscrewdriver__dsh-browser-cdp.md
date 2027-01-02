# drscrewdriver/dsh-browser-cdp

⭐ 103 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/drscrewdriver/dsh-browser-cdp) · [官网](https://www.npmjs.com/package/dsh-browser-cdp) · 个人维护 · 中文 README

**让 Agent 通过 CDP 接入真实浏览器的 DSH 插件**

面向 DeepSeek Harness（DSH）宿主的浏览器插件：以 39 个 bcdp_* 结构化工具驱动 Chrome/Edge/Brave/ego-lite/Tabbit/Lightpanda 等浏览器，通过 Chrome DevTools Protocol 供 agent 操作网页。关键机制：仅 bcdp_help 常驻、其余工具按批次解锁以控制 schema 开销；内置 ego 兼容 Chromium 运行时（--no-sandbox wrapper）免额外安装；实时观察窗（SSE 推流/CDP JPEG/FFmpeg 后端）支持人工直接点击、滚动、中文输入与元素点选引用；提供按域名登录态导入与磁盘持久化 Profile。限制：依赖 DSH 宿主特定版本窗口，headless 会话无观察窗。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 39 个 bcdp_* 工具按活动批次解锁，非浏览器会话不缴 schema token
- 实时观察窗：SSE 推流、鼠标直操回传 CDP、元素点选引用进对话输入框
- 内置 ego 兼容 Chromium 运行时，root/Docker/无显示器免配置运行
- bcdp_login_import 按域名导入系统浏览器登录态，跨重启持久化

## 适用场景

- 让 agent 登录知网/谷歌学术翻页抓取文献并下载 PDF
- agent 填表遇验证码时人工在观察窗接管后再交还
- QA/冒烟测试：agent 在产品页面上操作并回看轨迹
- 观察并接管 agent 对 DSH 自身界面的操作

## 场景标签

`浏览器自动化` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L13: > 看得见的 Agent 浏览器（CDP 接入），同时驱动 egolite / Tabbit / Chrome / Edge / Brave / Lightpanda。常驻只有 `bcdp_help`（504 字符，零副作用入口 
> L45: 一款 **CDP 浏览器代理**：内置 **ego 兼容运行时**（供 AI Agent 用的 Chromium，来源与许可逐文件见 THIRD_PARTY_NOTICES.md）接入 DeepSeek Harness，以 **3

## 星数曲线

```mermaid
xychart-beta
    title "drscrewdriver/dsh-browser-cdp 星数(近 23 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 53 --> 107
    line [57, 60, 63, 64, 66, 71, 73, 74, 76, 79, 80, 84, 87, 91, 92, 93, 94, 95, 96, 98, 102, 103, 103]
```

2026-12-03 57 → 2027-01-02 103（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `efdc53880927` · [字段定义](../../DATASET.md)*
