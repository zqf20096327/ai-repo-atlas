# phibrowser/phibrowser-linux

⭐ 18 · C++ · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/phibrowser/phibrowser-linux) · [官网](https://phibrowser.com) · 组织维护

**Linux 平台的 Chromium 系浏览器，AI 可选、本地优先**

基于 Chromium 的 Linux 桌面浏览器，日常浏览功能包括 Spaces、多配置、分屏、标签组、URL 规则、无痕空间等；AI 功能可开关，外部 AI 工具可通过接口驱动浏览器。仓库以 Apache 2.0 发布客户端库 libphi_client.so 与 React/TypeScript 外层 UI，浏览器引擎（自建 Chromium）以二进制分发且源码未公开；官方发布版由安装脚本安装更新，自建版本不登录 Phi 账户、不同步、以 guest 模式运行。面向 Linux 桌面用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 框架+客户端架构：二进制 Chromium 框架加载 libphi_client.so 驱动浏览器
- AI 可选，支持已有 AI 工具驱动浏览器
- Spaces、分屏、标签组、URL 规则等进阶浏览功能
- 客户端源码 Apache 2.0 开放，本地优先数据存储

## 适用场景

- 在 Linux 上使用 Chromium 系的日常浏览器
- 让已有 AI 工具代理操作浏览器
- 偏好数据留在本地的浏览环境

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: Phi Browser for Linux is a Chromium-based browser. It is a clean everyday browser first, with the power tools one re
> L36: - **Any AI is welcome.** Let the AI tools you already use drive Phi Browser for you.

## 星数曲线

```mermaid
xychart-beta
    title "phibrowser/phibrowser-linux 星数(近 10 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-29"]
    y-axis "stars" 3 --> 19
    line [4, 5, 7, 8, 9, 10, 12, 16, 18, 18]
```

2026-12-16 4 → 2026-12-29 18（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `32ea6e60d3cf` · [字段定义](../../DATASET.md)*
