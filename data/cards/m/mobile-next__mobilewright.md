# mobile-next/mobilewright

⭐ 566 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/mobile-next/mobilewright) · [官网](https://mobilewright.dev) · 组织维护

**给开发者的移动端自动化测试框架：一套 API 控制 iOS/Android**

面向移动自动化与端到端测试的 Node.js 框架，受 Playwright 开发体验启发，提供四种使用形态：Test（扩展 Playwright Test 的测试运行器）、CLI（供编码 agent 经 shell 控制设备并输出可访问性快照）、MCP server（供 agent 经 Model Context Protocol 结构化调用设备工具）、Library（JS/TS 脚本自动化）。支持模拟器、仿真器与真机，含自动等待、断言重试、HTML 报告、Appium/Maestro 迁移技能，测试与脚本也可接云端设备商。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种使用形态：Test / CLI / MCP / Library，统一一套 API
- iOS 与 Android 的模拟器、仿真器、真机自动化
- CLI 返回含元素引用的可访问性快照，操作后打印对应测试代码
- 提供 Appium 与 Maestro 迁移的 agent skill

## 适用场景

- 为 iOS/Android 原生与混合应用写端到端测试并在 CI 运行
- 让编码 agent 探索设备上的应用流程并生成可复用测试
- 把既有 Appium 或 Maestro 用例逐步迁移到本框架
- 在脚本中自动化截图与设备操作

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: **Mobilewright is a framework for mobile automation and testing.** Control iOS and Android devices, simulators, and 
> L282: - **Agent workflows** — use the CLI for shell-based agents or MCP for agents that call structured tools.
> L211: Mobilewright MCP gives AI agents device control through the Model Context Protocol. The `@mobilewright/mcp` packag

## 星数曲线

```mermaid
xychart-beta
    title "mobile-next/mobilewright 星数(近 20 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 513 --> 570
    line [517, 528, 530, 533, 536, 538, 541, 542, 541, 543, 547, 548, 550, 555, 557, 559, 564, 565, 566, 566]
```

2026-12-04 517 → 2027-01-02 566（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `6a92fb92d2fe` · [字段定义](../../DATASET.md)*
