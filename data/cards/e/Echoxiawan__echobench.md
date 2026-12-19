# Echoxiawan/echobench

⭐ 79 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/Echoxiawan/echobench) · 个人维护 · 中文 README

**给 QA 和开发者的本机优先移动 App 测试工作台**

EchoBench 是一款本机优先的 Android/iOS 移动测试工作台：在浏览器中操作设备镜像，通过 Appium UI 树识别目标，把点击、输入、滑动、返回录制为可编辑回放的 YAML DSL，并支持定位器候选实时校验、断言、批量回放（矩阵/分片调度与 webhook 报告）、一机操作多机执行。脚本可导出为 WebdriverIO/Python/Java 在外部运行。AI 功能为可选：配置 OpenAI 兼容端点（含本地模型）后按标题导出 CSV 测试用例。以源码浏览器模式或 Electron 桌面版运行，数据保留在本机，无账号与云端依赖。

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

- 录制为可编辑回放的 YAML DSL，并支持 WebdriverIO/Python/Java 多语言导出
- 多设备同步：操作一台，动作广播到所有参与设备
- 定位器候选生成与实时唯一性校验，失败时回退安全候选
- 可选 AI 用例导出，支持任意 OpenAI 兼容端点包括本地模型

## 适用场景

- 在本地为 Android/iOS App 录制并回放自动化测试步骤
- 一台设备操作、多台设备同步执行做兼容性比对
- 把手工操作步骤导出为 WebdriverIO/Python/Java 脚本
- 配置 OpenAI 兼容端点从测试标题生成 CSV 用例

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
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-19"]
    y-axis "stars" 26 --> 90
    line [31, 36, 44, 52, 64, 82, 83, 84, 85, 81, 81]
```

2026-11-20 31 → 2026-12-19 81（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `74bc4618ec5e` · [字段定义](../../DATASET.md)*
