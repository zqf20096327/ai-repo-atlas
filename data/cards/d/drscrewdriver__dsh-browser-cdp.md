# drscrewdriver/dsh-browser-cdp

⭐ 64 · JavaScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/drscrewdriver/dsh-browser-cdp) · [官网](https://www.npmjs.com/package/dsh-browser-cdp) · 个人维护 · 中文 README

**让 DSH agent 通过 CDP 接入真实浏览器并实时可见可接管**

DeepSeek Harness（DSH）的浏览器插件：内置 ego 兼容 Chromium 运行时，以 35 个结构化 bcdp_* 工具让 agent 驱动 Chrome/Edge/Brave/Lightpanda/Tabbit 等浏览器，通过 CDP 端点、本机 ego CLI、Tabbit CLI 四类连接目标接入。核心机制是按活动批次解锁工具（常驻仅 bcdp_help）以降低 schema token 占用，并配 SSE 实时观察窗：支持点击/滚动/中文输入、点选元素引用进输入框、验证码提醒、登录态按域名导入与磁盘持久化。需 DSH 0.1.7-rc.1+ 与 Node ≥22。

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

- 35 个 bcdp_* 工具按活动批次解锁，常驻仅 504 字符的 bcdp_help
- 实时观察窗：CDP JPEG/FFmpeg 双后端推流，鼠标直接操作真实浏览器
- 登录态按域名导入（兼容 Chrome 127+ App-Bound Encryption）并持久化
- 四类连接目标：CDP 端点/ego CLI/Tabbit CLI/Lightpanda，有序优先级

## 适用场景

- 让 agent 登录知网/谷歌学术抓取文献，观察窗实时监督并随时接管
- agent 填表遇验证码时人工接管点击后交还继续
- 用 agent 对产品做 QA/冒烟测试并回看操作轨迹
- 观察 agent 操作 DSH 自身界面（self-observation）

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: > 看得见的 Agent 浏览器（CDP 接入），同时驱动 egolite / Tabbit / Chrome / Edge / Brave / Lightpanda。常驻只有 `bcdp_help`（504 字符，零副作用入口 
> L45: 一款 **CDP 浏览器代理**：内置 **ego 兼容运行时**（供 AI Agent 用的 Chromium，来源与许可逐文件见 THIRD_PARTY_NOTICES.md）接入 DeepSeek Harness，以 **3

## 星数曲线

```mermaid
xychart-beta
    title "drscrewdriver/dsh-browser-cdp 星数(近 18 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 11 --> 68
    line [15, 29, 32, 33, 43, 45, 39, 40, 41, 46, 47, 49, 50, 51, 57, 60, 63, 64]
```

2026-11-07 15 → 2026-12-07 64（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `017db06aca30` · [字段定义](../../DATASET.md)*
