# Echoxiawan/Astra

⭐ 295 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/Echoxiawan/Astra) · 个人维护 · 中文 README

**用自然语言编写并在真机上执行移动端 UI 测试的 AI 平台**

面向 Android/iOS 真机（含 App+H5 混合 WebView）与 WebUI 的开源 UI 自动化测试平台。测试人员以自然语言描述前置条件、操作与断言，平台结合多模态模型与 Appium 2（移动/混合）、Playwright（Web）理解屏幕、定位元素并执行步骤；用例跑通后导出可独立运行的 pytest + Appium / pytest + Playwright 脚本，供后续回归不再调用 AI。平台同时管理设备、浏览器槽位、用例、套件、计划、执行与报告，提供 Feishu 通知与步骤级日志截图。部署依赖 MySQL 8、Redis 6、Appium 2 与 OpenAI 兼容模型端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 执行模式捕获成功轨迹，生成独立 pytest + Appium/Playwright 脚本
- App+H5 混合自动化：NATIVE_APP↔WEBVIEW 上下文自动切换与 Shadow DOM 快照
- 多设备/浏览器槽位调度，按平台、分组、标签或目标过滤执行
- Docker Compose 一键部署 web/API/worker/beat/playwright-server

## 适用场景

- 移动 App 的探索性测试与初始自动化脚本生成
- 已稳定用例的每日批量回归执行（脚本模式不调用 AI）
- WebUI 桌面端与移动 H5 视口的自动化测试
- 团队级测试资产管理：用例、套件、计划、执行报告

## 场景标签

`GUI 自动化` `代码生成` · 领域:效率与自动化

## 证据(README 行号)

> L19: Astra is an open-source UI automation platform for real **Android / iOS** devices (including **App+H5 hybrid WebVie
> L51: - **AI execution and script capture** — Multimodal models read the page tree / DOM snapshot and screenshots; succes
> L70: - An OpenAI-compatible multimodal model endpoint.

## 星数曲线

```mermaid
xychart-beta
    title "Echoxiawan/Astra 星数(近 22 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 61 --> 316
    line [82, 112, 114, 115, 120, 132, 181, 199, 230, 256, 278, 284, 287, 291, 289, 290, 291, 292, 293, 294, 295, 295]
```

2026-11-30 82 → 2026-12-29 295（+213）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `f2abaa5d1518` · [字段定义](../../DATASET.md)*
