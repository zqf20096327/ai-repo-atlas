# drscrewdriver/dsh-browser-cdp

⭐ 63 · JavaScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/drscrewdriver/dsh-browser-cdp) · [官网](https://www.npmjs.com/package/dsh-browser-cdp) · 个人维护 · 中文 README

**DSH 插件：让 Agent 经 CDP 驱动真实浏览器并实时可见可接管**

面向 DeepSeek Harness（DSH）的浏览器插件：内置 ego 兼容 Chromium 运行时，通过 Chrome DevTools Protocol 提供远端目标连接与激活，并注册 35 个 bcdp_* 结构化工具供 agent 驱动浏览器。配套实时观察前端：CDP JPEG/FFmpeg H.264 双后端推流、监控窗直接点击/滚动/中文输入、元素点选引用进对话输入框、登录态按域名导入与磁盘持久化。连接方式支持 CDP 端点、本机 ego CLI、本机 Tabbit CLI 与 Lightpanda。Node≥22，浏览器自动发现或指定，root/无显示器免配置；观察窗需带图形界面的 DSH Web。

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
- 实时观察窗：推流、直接操作、点选元素引用进输入框
- 登录态按域名导入，兼容 Chrome 127+ App-Bound Encryption
- CDP 端点 / ego CLI / Tabbit CLI / Lightpanda 四类有序连接

## 适用场景

- 让 agent 登录知网或谷歌学术抓取文献，我在旁边看着它翻页下载
- agent 填表遇到验证码时我直接接管点掉再交还
- 用 agent 做自家产品的 QA 冒烟测试并回看操作轨迹

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: > 看得见的 Agent 浏览器（CDP 接入），同时驱动 egolite / Tabbit / Chrome / Edge / Brave / Lightpanda。常驻只有 `bcdp_help`（504 字符，零副作用入口 
> L45: 一款 **CDP 浏览器代理**：内置 **ego 兼容运行时**（供 AI Agent 用的 Chromium，来源与许可逐文件见 THIRD_PARTY_NOTICES.md）接入 DeepSeek Harness，以 **3
> L114: dsh plugin --profile web add github:drscrewdriver/dsh-browser-cdp

## 星数曲线

```mermaid
xychart-beta
    title "drscrewdriver/dsh-browser-cdp 星数(近 17 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06"]
    y-axis "stars" 11 --> 67
    line [15, 29, 32, 33, 43, 45, 39, 40, 41, 46, 47, 49, 50, 51, 57, 60, 63]
```

2026-11-06 15 → 2026-12-06 63（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `82f9eccf93ba` · [字段定义](../../DATASET.md)*
