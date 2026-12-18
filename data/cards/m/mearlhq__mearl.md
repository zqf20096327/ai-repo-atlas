# mearlhq/mearl

⭐ 119 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/mearlhq/mearl) · [官网](https://mearlhq.github.io/mearl/) · 组织维护 · 中文 README

**让 AI Agent 操作与验证网页、桌面与手机应用的接入工具**

Mearl 提供一套 CLI、Skill 与可选 MCP 接入，让 AI Agent 复用用户已登录的 Chrome 配置与登录态：操作页面元素、读取网络请求与控制台日志、实时 Mock 接口响应、免开标签页带 Cookie 发送 HTTP 请求，并可将重复检查流程封装为 Skill。通过按需安装官方 Provider，同一套命令可延伸到 macOS/Windows/Linux 原生桌面应用与 Android/iOS 真机及模拟器。安装需 Node.js 20.18.0+，Chrome 扩展方式要求 Chrome 120+，源码构建需 Node.js 22.23.4+ 与 pnpm。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 复用已登录 Chrome 的标签页与登录态，免额外下载浏览器
- 检查点抓包与实时 Mock 验证空态/异常分支，免标签页带 Cookie 直发请求
- 官方 Provider 延伸到桌面原生 App 与 Android/iOS 真机（Android 免 APK、零 adb Wi-Fi 直连）
- CLI、Skill、mearl run 脚本、TypeScript SDK 与可选 MCP 多种接入方式

## 适用场景

- 让编码 Agent 在真实浏览器里操作页面并验证功能
- 验证页面的空态和异常分支而不用改后端数据
- 一套流程同时覆盖网页、桌面原生 App 与手机真机测试

## 场景标签

`浏览器自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L19: 从你日常已登录的 Chrome 起步——运行 `npx @mearl/setup` 即可通过 CLI、Skill 或可选 MCP 接入，无需额外下载浏览器。Agent 可直接复用现有标签页与登录态，操作页面、查看网络请求与控制台日
> L30: - **低上下文接入与流程复用**。默认支持 CLI、Skill 与 `mearl run` 批量脚本，也提供 TypeScript SDK 与可选 MCP Server；重复任务可封装为带命令或工具箱界面的 Skill。
> L29: - **控制桌面 App 与手机**。按需安装官方 Provider，免扩展操作 macOS / Windows / Linux 原生 App，或通过 USB / Wi-Fi 无线连接 Android（免辅助 APK、支持零 `a

## 星数曲线

```mermaid
xychart-beta
    title "mearlhq/mearl 星数(近 7 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 9 --> 97
    line [16, 27, 37, 50, 60, 70, 90]
```

2026-12-12 16 → 2026-12-18 90（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `005c4b900598` · [字段定义](../../DATASET.md)*
