# Echoxiawan/Astra

⭐ 293 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/Echoxiawan/Astra) · 个人维护 · 中文 README

**测试人员用自然语言编写移动端/UI 自动化测试并由 AI 真机执行的平台**

面向 Android/iOS 真机（含 App+H5 混合 WebView）与 WebUI 的开源自动化测试平台：测试人员用自然语言描述前置条件、操作与断言，平台调用多模态模型读取页面树/DOM 快照与截图来定位元素并执行步骤；移动端走 Appium 2，Web 走独立 Playwright 引擎。提供设备与浏览器槽位调度、用例/套件/计划/报告的测试管理，AI 跑通的单个用例可导出为可独立运行的 pytest + Appium/Playwright 脚本用于无 AI 回归。Docker Compose 部署，Appium 与设备代理为独立的宿主机进程；依赖外部 MySQL、Redis、OpenAI 兼容模型端点及 OSS（或本地磁盘回退）。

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

- 多模态模型读取页面树/DOM 快照与截图，执行自然语言测试步骤
- AI 跑通后生成可独立运行的 pytest + Appium/Playwright 脚本
- App+H5 混合自动切换 NATIVE_APP ↔ WEBVIEW 上下文
- 多设备/浏览器槽位调度与完整测试管理（用例/套件/计划/报告）

## 适用场景

- 用自然语言为 Android/iOS 真机编写并执行 UI 自动化用例
- 把 AI 跑通的用例沉淀成 pytest 脚本做日常批量回归
- 管理多台真机与 Web 环境的测试调度和执行报告
- 从 Echobench 导出的 CSV/PY 文件导入用例与脚本

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L19: Astra is an open-source UI automation platform for real **Android / iOS** devices (including **App+H5 hybrid WebVie
> L46: |AI execution|Yes|New cases, exploration, initial script generation|Generates a script after a manual, non-debug si
> L51: - **AI execution and script capture** — Multimodal models read the page tree / DOM snapshot and screenshots; succes

## 星数曲线

```mermaid
xychart-beta
    title "Echoxiawan/Astra 星数(近 22 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 46 --> 315
    line [68, 80, 81, 82, 112, 114, 115, 120, 132, 181, 199, 230, 256, 278, 284, 287, 291, 289, 290, 291, 292, 293]
```

2026-11-25 68 → 2026-12-24 293（+225）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `c2562f6f3e45` · [字段定义](../../DATASET.md)*
