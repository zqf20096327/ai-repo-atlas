# mobile-next/mobilewright

⭐ 530 · TypeScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/mobile-next/mobilewright) · [官网](https://mobilewright.dev) · 组织维护

**移动端自动化测试框架：统一 API 驱动 iOS/Android 真机与模拟器**

面向移动端开发者的自动化与 E2E 测试框架，以 Playwright 风格 API 控制真实设备、模拟器与仿真器上的原生及混合应用。提供四种使用形态：扩展 Playwright Test 的测试框架、供编码代理经 shell 调用的 CLI（返回带元素引用的 accessibility 快照）、给 AI 代理提供结构化工具的 MCP 服务器，以及 JavaScript/TypeScript 库。附带代码生成、Inspector、HTML 报告等开发工具。要求 Node.js 22.12+，iOS 需 Xcode、Android 需 JDK 与 Android SDK。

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

- 单套 API 覆盖 iOS/Android 真机、模拟器、仿真器自动化
- Playwright 风格定位器、自动等待与重试断言
- 提供 CLI 与 MCP 服务器供编码代理控制设备
- Codegen 录制测试与 HTML 报告

## 适用场景

- 为 iOS/Android 应用编写可重复的端到端测试
- 让 Claude Code/Cursor 等编码代理探索应用流程并生成测试
- 在 CI 中运行多设备移动测试并生成报告

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: **Mobilewright is a framework for mobile automation and testing.** Control iOS and Android devices, simulators, and 
> L193: Mobilewright MCP gives AI agents device control through the Model Context Protocol. The `@mobilewright/mcp` packag
> L261: - **iOS and Android** — automate native and hybrid apps on simulators, emulators, and real devices.

## 星数曲线

```mermaid
xychart-beta
    title "mobile-next/mobilewright 星数(近 22 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 445 --> 537
    line [452, 470, 469, 470, 471, 474, 478, 479, 480, 483, 484, 485, 488, 495, 497, 498, 499, 500, 517, 528, 530, 530]
```

2026-11-07 452 → 2026-12-07 530（+78）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `333ca71eedf9` · [字段定义](../../DATASET.md)*
