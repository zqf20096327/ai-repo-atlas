# PerryLink/dsh-click

⭐ 29 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/PerryLink/dsh-click) · [官网](https://www.npmjs.com/package/dsh-click) · 个人维护 · 中文 README

**DeepSeek Harness 的桌面控制插件：让模型观察并操作 Windows 窗口**

面向 DeepSeek Harness 的社区插件（Windows 优先），提供 screen_read/screen_shot 读取无障碍树与像素，click/type/scroll/key/app_launch 按元素 id 或坐标操作窗口。每个变更动作须引用新鲜观察（basedOn），默认过 ctx.approval 审批，前后校验目标进程身份，不抢前台焦点，观察与操作写入脱敏审计事件。当前仅 Windows（UIA）后端，macOS/Linux 调用失败关闭。通过 dsh plugin 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- screen_read 输出无障碍树+像素提示，纯文本模型无需图像能力即可用
- basedOn 新鲜度校验、审批门禁、进程身份前后复验的三重安全边界
- 默认不抢前台焦点（focusFallback: never），审计事件脱敏落日志
- screen_find 提供可选 OCR（tesseract）或视觉 grounding 定位

## 适用场景

- 让 DeepSeek agent 代为操作 Windows 桌面应用（点击、输入、启动程序）
- 纯文本模型通过无障碍树观察屏幕并执行 GUI 操作
- 需要对每次桌面变更操作留审批与审计记录的自动化场景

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `144c59654180` · [字段定义](../../DATASET.md)*
