# PerryLink/dsh-click

⭐ 29 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/PerryLink/dsh-click) · [官网](https://www.npmjs.com/package/dsh-click) · 个人维护 · 中文 README

**DeepSeek Harness 插件：让模型观察并操作 Windows 桌面，带审批与审计**

DeepSeek Harness 社区插件（与官方无关），为模型提供 Windows 原生桌面控制：screen_read 读无障碍树、screen_shot 截图，click/type/scroll/key 按元素 id 或坐标操作窗口。变更动作须引用新鲜观察、过审批门禁并前后校验进程身份；默认不抢前台焦点，写入脱敏审计事件。纯文本模型完整可用；仅实现 Windows 后端，macOS/Linux 失败关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- screen_read 读无障碍树 + screen_shot 截图，纯文本模型无需视觉模型即可使用
- click/type/scroll/key 窗口级操作：UIA invoke 优先、post 消息回退，默认不抢前台焦点
- 安全边界：basedOn 新鲜度校验 + ctx.approval 审批 + 进程身份前后复验 + 脱敏审计事件
- screen_find 为无障碍树缺失的应用提供可选 OCR（tesseract）/视觉 grounding 定位

## 适用场景

- 让 AI agent 在 Windows 上代为操作桌面应用（打开程序、点击按钮、输入文本）
- 为纯文本模型提供屏幕观察与窗口操作能力
- 在需要审批控制与审计留痕的场景下自动化桌面操作

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: 面向 DeepSeek Harness 的原生桌面控制插件（Windows 优先）：无障碍树与像素提示让纯文本模型也能“看”，窗口级点击与输入让模型“动”，审批、新鲜度与进程身份校验守在中间。
> L34: > **与官方 Computer Use（CUA）的关系**：官方 Computer Use 现为内置 `ui-cua` 设置（0.3.0-rc.3 起在 macOS 与 Windows 上默认开启，不再随 CLI 安装单独 bu
> L42: `dsh-click` 给模型一条完整的「观察 → 行动」通道：先用 `screen_read` 读窗口的无障碍树（元素 id、类型、名称、矩形、支持的模式）与像素位置提示，或用 `screen_shot` 截一张图；再用 `cl

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-click 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-03", "2026-12-22"]
    y-axis "stars" 26 --> 30
    line [27, 28, 29, 29]
```

2026-11-23 27 → 2026-12-22 29（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `93ece71d00fa` · [字段定义](../../DATASET.md)*
