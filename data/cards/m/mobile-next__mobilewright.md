# mobile-next/mobilewright

⭐ 543 · TypeScript · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/mobile-next/mobilewright) · [官网](https://mobilewright.dev) · 组织维护

**面向开发者的 iOS/Android 移动自动化与 E2E 测试框架**

Mobilewright 是一个移动自动化与测试框架，通过统一 API 控制 iOS 与 Android 的模拟器、仿真器与真机，开发者体验参照 Playwright。提供四种使用路径：扩展 Playwright Test 的端到端测试、供编码 agent 通过 shell 调用的 CLI、为 AI agent 提供结构化工具的 MCP 服务器、以及 JavaScript/TypeScript 自动化库。要求 Node.js 22.12+，iOS 需 macOS/Xcode，Android 需 JDK 与 Android SDK。支持 WebView、自动等待、HTML 报告与云设备。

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

- 一套 API 覆盖 iOS/Android 模拟器、仿真器与真机的原生与混合应用自动化
- 提供 Test/CLI/MCP/Library 四种接入路径
- CLI 返回带元素引用的无障碍快照，操作后输出对应测试代码
- 提供 Agent 技能（mobilewright-write-tests）与 MCP 服务器供 AI agent 控制设备

## 适用场景

- 为 iOS/Android 应用编写可重复运行的端到端测试
- 让编码 agent 探索应用流程并生成 Mobilewright 测试
- 在 CI（GitHub Actions）中运行移动端 E2E 测试
- 通过脚本自动化控制真机或模拟器上的应用并截图

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: **Mobilewright is a framework for mobile automation and testing.** Control iOS and Android devices, simulators, and 
> L19: |Mobilewright MCP|AI agents using structured tools|`npx -y @mobilewright/mcp@latest`|
> L193: Mobilewright MCP gives AI agents device control through the Model Context Protocol. The `@mobilewright/mcp` packag

## 星数曲线

```mermaid
xychart-beta
    title "mobile-next/mobilewright 星数(近 22 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 472 --> 548
    line [478, 479, 480, 483, 484, 485, 488, 495, 497, 498, 499, 500, 517, 528, 530, 533, 536, 538, 541, 542, 541, 541]
```

2026-11-17 478 → 2026-12-16 541（+63）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `486a3651db8e` · [字段定义](../../DATASET.md)*
