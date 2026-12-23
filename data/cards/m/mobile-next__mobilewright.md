# mobile-next/mobilewright

⭐ 550 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/mobile-next/mobilewright) · [官网](https://mobilewright.dev) · 组织维护

**移动端自动化测试框架：一套 API 控制 iOS/Android 设备与应用**

受 Playwright 启发的移动自动化与测试框架，从 Node.js 代码、脚本、编码 agent 或 MCP 客户端控制 iOS 与 Android 的模拟器、仿真器和真机。提供四种形态：扩展 Playwright Test 的测试包（device/screen fixture、自动等待、HTML 报告）、面向 shell agent 的 CLI（返回带元素引用的 accessibility 快照）、供 AI agent 调用的 MCP 服务器，以及脚本库。支持 WebView、deep link、截图与云端/远程设备。需 Node.js 22.12+；本地自动化需 Xcode 或 Android SDK/JDK 环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一套 API 自动化 iOS/Android 原生与混合应用（模拟器/仿真器/真机）
- Playwright 风格 API：可链式 locator、自动等待、重试断言、HTML 报告
- CLI 输出带元素引用的 accessibility 快照，并回显对应 Mobilewright 代码
- MCP 服务器向 AI agent 提供设备发现、安装、手势、截图等工具

## 适用场景

- 为 iOS/Android 应用编写可重复的端到端测试并在 CI 运行
- 让编码 agent 探索 app 流程并生成测试
- 通过 MCP 从 Claude Desktop/Cursor 直接操控手机设备
- 用脚本批量自动化截图与应用操作

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: **Mobilewright is a framework for mobile automation and testing.** Control iOS and Android devices, simulators, and 
> L263: - **iOS and Android** — automate native and hybrid apps on simulators, emulators, and real devices.

## 星数曲线

```mermaid
xychart-beta
    title "mobile-next/mobilewright 星数(近 20 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-23"]
    y-axis "stars" 479 --> 556
    line [485, 488, 495, 497, 498, 499, 500, 517, 528, 530, 533, 536, 538, 541, 542, 541, 543, 547, 548, 550]
```

2026-11-24 485 → 2026-12-23 550（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `0b3764c2a315` · [字段定义](../../DATASET.md)*
