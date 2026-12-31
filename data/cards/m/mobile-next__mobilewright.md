# mobile-next/mobilewright

⭐ 565 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/mobile-next/mobilewright) · [官网](https://mobilewright.dev) · 组织维护

**面向移动端 iOS/Android 应用与设备的自动化测试框架**

以 Playwright 风格 API 统一控制 iOS 与 Android 的模拟器、仿真器和真机，提供四种使用形态：扩展 Playwright Test 的端到端测试包、shell 命令行工具、MCP 服务器和 JS/TS 脚本库。测试包提供 device/screen fixtures、自动等待定位器、重试断言与 HTML 报告；CLI 输出带元素引用的 accessibility 快照；并附带教 coding agent 编写测试与从 Appium 迁移的技能插件。本地自动化需 Node.js 22.12+，iOS 需 Xcode，Android 需 JDK 与 Android SDK，真机需开发者签名描述文件。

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

- 一套 API 覆盖 iOS/Android 模拟器、仿真器与真机
- Playwright 风格 API：链式定位器、自动等待、重试断言
- 面向 coding agent 的 CLI 与 MCP 服务器两种接入方式
- 内置从 Appium 迁移测试套件的 agent 技能

## 适用场景

- 为 iOS 和 Android 应用编写端到端回归测试
- 让 coding agent 通过 CLI 或 MCP 探索应用流程并生成测试
- 在真机上自动化原生与混合应用并截屏验证
- 把已有 Appium 测试套件逐步迁移到新框架

## 场景标签

 · 领域:移动开发/测试自动化

## 证据(README 行号)

> L7: **Mobilewright is a framework for mobile automation and testing.** Control iOS and Android devices, simulators, and 
> L265: - **iOS and Android** — automate native and hybrid apps on simulators, emulators, and real devices.
> L197: Mobilewright MCP gives AI agents device control through the Model Context Protocol. The `@mobilewright/mcp` packag

## 星数曲线

```mermaid
xychart-beta
    title "mobile-next/mobilewright 星数(近 20 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 493 --> 571
    line [499, 500, 517, 528, 530, 533, 536, 538, 541, 542, 541, 543, 547, 548, 550, 555, 557, 559, 564, 565]
```

2026-12-02 499 → 2026-12-31 565（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f81b5df6cec8` · [字段定义](../../DATASET.md)*
