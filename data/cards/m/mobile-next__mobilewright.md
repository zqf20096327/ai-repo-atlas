# mobile-next/mobilewright

⭐ 566 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/mobile-next/mobilewright) · [官网](https://mobilewright.dev) · 组织维护

**给 iOS/Android 应用自动化与 E2E 测试的 Playwright 式框架**

统一 API 驱动 iOS 与 Android 的模拟器、仿真器与真机的移动自动化与测试框架，开发者体验参照 Playwright。提供四种使用形态：扩展 Playwright Test 的测试框架（device/screen fixtures、auto-waiting、HTML 报告）、供 shell 命令控制设备的 CLI（返回带元素引用的 accessibility 快照）、供 AI agent 调用结构化工具的 MCP 服务器，以及 JavaScript/TypeScript 脚本库。附带配套 agent skill 与迁移自 Appium 的 skill。要求 Node.js 22.12+，本地自动化需 Xcode 或 JDK 与 Android SDK。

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

- 统一 API 控制 iOS/Android 模拟器、仿真器与真机
- 四种形态：Test 测试框架、CLI、MCP 服务器、脚本库
- CLI 输出带元素引用的 accessibility 快照并可生成测试代码
- 提供 Claude Code/Cursor 插件与 Appium 迁移 skill

## 适用场景

- 给 iOS 和 Android 应用写可重复运行的端到端测试
- 让编码 agent 通过 CLI 或 MCP 探索并操作真机上的应用
- 用脚本自动化移动应用的交互与截图
- 把已有 Appium 测试套件逐步迁移过来

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: **Mobilewright is a framework for mobile automation and testing.** Control iOS and Android devices, simulators, and 
> L282: - **Agent workflows** — use the CLI for shell-based agents or MCP for agents that call structured tools.

## 星数曲线

```mermaid
xychart-beta
    title "mobile-next/mobilewright 星数(近 20 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 494 --> 572
    line [500, 517, 528, 530, 533, 536, 538, 541, 542, 541, 543, 547, 548, 550, 555, 557, 559, 564, 565, 566]
```

2026-12-03 500 → 2027-01-01 566（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `4ea68c170fff` · [字段定义](../../DATASET.md)*
