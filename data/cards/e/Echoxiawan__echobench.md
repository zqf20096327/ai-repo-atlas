# Echoxiawan/echobench

⭐ 81 · TypeScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/Echoxiawan/echobench) · 个人维护 · 中文 README

**面向 QA 与开发者的本机优先移动端录制回放测试工作台**

本机优先的 Android/iOS 移动测试工作台：在浏览器中操作设备镜像，通过 Appium UI 树识别目标，将点击、输入、滑动等操作录制为可编辑、可回放的 YAML DSL。提供多设备同步（一端操作多端执行）、定位器候选实时校验、断言编辑、批量 YAML 回放与 webhook 报告，并可导出 WebdriverIO/Python/Java 脚本。AI 功能为可选的测试用例 CSV 导出，需自行配置 OpenAI 兼容端点。从源码运行或打包为 Electron 桌面应用，数据保留在本地。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 操作录制为可回放的 YAML DSL，支持定位器优先与相对坐标
- 多设备同步：操作一台，其余设备执行相同动作
- 定位器候选生成与实时唯一性校验，失败时回退到安全候选
- 导出可在 EchoBench 外运行的 WebdriverIO/Python/Java 脚本

## 适用场景

- 为 Appium 手工调试录制并生成可维护的测试脚本
- 在多台 Android/iOS 设备上同步执行兼容性操作
- 本机环境下做定位器校验与单步调试回放

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L18: EchoBench is a **local-first** mobile test studio. You click on a device mirror in the browser; EchoBench sends the
> L44: - **Controllable AI** — AI is optional and works with any OpenAI-compatible endpoint, including local models.
> L101: - **AI test-case export** — configure an OpenAI-compatible endpoint globally, enter the test-case title manually, 

## 星数曲线

```mermaid
xychart-beta
    title "Echoxiawan/echobench 星数(近 11 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17"]
    y-axis "stars" 26 --> 90
    line [31, 36, 44, 52, 64, 82, 83, 84, 85, 81, 81]
```

2026-11-20 31 → 2026-12-17 81（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `93d06bfd7d81` · [字段定义](../../DATASET.md)*
