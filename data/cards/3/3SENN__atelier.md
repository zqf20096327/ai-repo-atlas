# 3SENN/atelier

⭐ 3 · TypeScript · MPL-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/3SENN/atelier) · [官网](https://atelierbrowser.eu) · 组织维护

**开源 AI 浏览器： companion 在真实标签页中替你操作网页**

基于 Chromium/Electron 的浏览器，内置 companion（Agent）在用户实际标签页中读取页面、点击、输入、填表、联网搜索，并支持持久记忆、MCP 连接器、技能与定时例程、端侧转写会议。完整浏览器功能含广告拦截、扩展商店、密码/passkeys 及多浏览器导入。运行在用户自己的 Anthropic API key 或 Claude 计划上，数据保留在本机，关键操作需确认，禁止输入密码与卡号。提供官方安装包与源码构建（Node.js 22.12+）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- companion 在真实标签页中执行浏览、填表、搜索与定时例程
- MCP 连接器、技能系统与端侧会议转写
- 描述即生成应用/技能，可打包为签名的 pack 分享
- 无账号无分析埋点，数据保留本机，凭据加密存于系统钥匙串

## 适用场景

- 让 AI 代理代我浏览网页并填写表单
- 用自然语言描述生成小应用或技能并分享给他人
- 需要无账号、数据本地化的浏览器

## 场景标签

`浏览器自动化` `语音识别` · 领域:效率与自动化

## 证据(README 行号)

> L12: Atelier is a Chromium-based browser (Electron) with a companion that works in your real tabs while you watch. It re
> L39: - **Private by design.** Your data stays on your computer. There is no Atelier account and no analytics; besides th

## 星数曲线

```mermaid
xychart-beta
    title "3SENN/atelier 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `ccffccfe6dfe` · [字段定义](../../DATASET.md)*
