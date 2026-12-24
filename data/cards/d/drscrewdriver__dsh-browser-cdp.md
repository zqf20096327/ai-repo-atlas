# drscrewdriver/dsh-browser-cdp

⭐ 95 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/drscrewdriver/dsh-browser-cdp) · [官网](https://www.npmjs.com/package/dsh-browser-cdp) · 个人维护 · 中文 README

**DSH 插件：让 Agent 通过 CDP 驱动真实浏览器并可实时观察接管**

面向 DeepSeek Harness（DSH）的浏览器插件，通过 Chrome DevTools Protocol 将 Agent 接入真实 Chrome/Edge/Brave/Lightpanda 等浏览器，以 35 个结构化 bcdp_* 工具驱动网页操作。提供实时观察窗（SSE 推流、CDP JPEG / FFmpeg H.264 双后端），支持直接点击、滚动、中文输入与元素点选引用；登录态按域名导入并落盘持久化，兼容 Chrome 127+ App-Bound Encryption。插件包内置 ego 兼容运行时，无需额外浏览器；34 个工具按活动批次解锁以降低 schema token 消耗。需 DSH 宿主（>=0.1.0-rc.2 <0.4.0-0）与 Node ≥ 22。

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

- 35 个结构化 CDP 工具驱动真实浏览器，工具按活动批次解锁
- 实时观察窗：SSE 推流、直接点击/滚动/中文输入、点选元素引用进对话
- 按域名导入系统浏览器登录态，cookie 不进日志，导入前自动备份
- 内置 ego 兼容运行时，root/Docker/无显示器免配置

## 适用场景

- 让 Agent 登录知网/谷歌学术翻页收集文献，观察窗中监控其操作
- Agent 填表遇到验证码时人工直接接管点击后交还
- 用 Agent 对产品做 QA/冒烟测试并回看操作轨迹
- 观察并接管 Agent 对 DSH 自身界面的操作

## 场景标签

`浏览器自动化` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L45: 一款 **CDP 浏览器代理**：内置 **ego 兼容运行时**（供 AI Agent 用的 Chromium，来源与许可逐文件见 THIRD_PARTY_NOTICES.md）接入 DeepSeek Harness，以 **3
> L13: > 看得见的 Agent 浏览器（CDP 接入），同时驱动 egolite / Tabbit / Chrome / Edge / Brave / Lightpanda。常驻只有 `bcdp_help`（504 字符，零副作用入口 

## 星数曲线

```mermaid
xychart-beta
    title "drscrewdriver/dsh-browser-cdp 星数(近 23 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 36 --> 99
    line [41, 46, 47, 49, 50, 51, 57, 60, 63, 64, 66, 71, 73, 74, 76, 79, 80, 84, 87, 91, 92, 93, 94]
```

2026-11-25 41 → 2026-12-24 94（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `e63ad1d31d20` · [字段定义](../../DATASET.md)*
