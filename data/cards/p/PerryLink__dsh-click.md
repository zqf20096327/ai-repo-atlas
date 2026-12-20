# PerryLink/dsh-click

⭐ 29 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/PerryLink/dsh-click) · [官网](https://www.npmjs.com/package/dsh-click) · 个人维护 · 中文 README

**给 DeepSeek Harness 提供审批门控桌面控制能力的插件**

面向 DeepSeek Harness 的社区插件（Windows 优先），通过 Windows UIAutomation 与 Win32 输入为模型提供观察-行动通道：screen_read 读取无障碍树与像素提示、screen_shot 截图、click/type/scroll/key/app_launch 操作窗口。每个变更性动作须引用新鲜观察（basedOn），穿过新鲜度校验、ctx.approval 审批与进程身份前后复验三层边界，默认不抢前台焦点，观察与操作写入脱敏审计事件。支持纯文本模型（screen_read 输出结构化文本），macOS/Linux 后端未实现、调用失败关闭。经 dsh plugin 命令安装，支持 npm/git/tarball 渠道与 DSH Market 市场。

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

- screen_read 输出无障碍树结构化文本，纯文本模型无需图像能力即可观察桌面
- 变更动作强制 basedOn 新鲜度校验 + 审批门禁 + 进程身份前后复验
- 默认不抢前台焦点（focusFallback: never），操作前后写脱敏审计事件
- 可选 tesseract OCR 与视觉 grounding 定位无障碍树缺失的应用目标

## 适用场景

- 让 agent 在 Windows 桌面上安全地操作应用窗口（点击、输入、启动程序）
- 纯文本模型驱动需要屏幕观察与操作的自动化流程
- 需要每次桌面操作留审计记录、走审批流程的企业内部 agent 部署

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: 面向 DeepSeek Harness 的原生桌面控制插件（Windows 优先）：无障碍树与像素提示让纯文本模型也能“看”，窗口级点击与输入让模型“动”，审批、新鲜度与进程身份校验守在中间。
> L34: > **与官方 Computer Use（CUA）的关系**：官方 Computer Use 现为内置 `ui-cua` 设置（0.3.0-rc.3 起在 macOS 与 Windows 上默认开启，不再随 CLI 安装单独 bu
> L276: |Harness|DeepSeek Harness `dsh-v0.3.0-rc.4`（GitHub tag，2026-12-18 已核验）。已于 2026-11-18 对照 `dsh-v0.1.7-alpha.1` maste

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-click 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-12-03", "2026-12-20"]
    y-axis "stars" 25 --> 30
    line [26, 27, 28, 29, 29]
```

2026-11-21 26 → 2026-12-20 29（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d0c859b6a4e1` · [字段定义](../../DATASET.md)*
