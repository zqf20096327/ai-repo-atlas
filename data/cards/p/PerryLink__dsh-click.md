# PerryLink/dsh-click

⭐ 29 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/PerryLink/dsh-click) · [官网](https://www.npmjs.com/package/dsh-click) · 个人维护 · 中文 README

**面向 DeepSeek Harness 的审批门禁桌面控制插件（Windows 优先）**

以 cordis 插件形式接入 DeepSeek Harness，提供 screen_shot/screen_read/screen_find 观察工具与 click/type/scroll/key/app_launch 动作工具：无障碍树加像素提示供纯文本模型读取屏幕，操作须引用新鲜观察并经审批门禁。安全边界包含 basedOn 新鲜度校验（像素哈希/控件树）、默认审批、进程身份前后复验、脱敏审计事件与失败关闭；默认不抢前台焦点。当前仅 Windows（UIA + PowerShell helper）后端可用，macOS/Linux 调用会以明确原因失败。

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

- 观察-行动双面工具：screen_read/screen_shot 只读，click/type/scroll/key 窗口级操作
- 每个变更动作必过 basedOn 新鲜度、审批门禁与进程身份复验三重校验
- 输出脱敏的 dsh-click/observed、dsh-click/action 审计事件，无网络请求不落盘凭据
- 纯文本模型完整可用（结构化无障碍树），视觉模型额外获得截图图像

## 适用场景

- 让模型代替我操作 Windows 桌面应用完成点击输入
- 在需要审批留痕的自动化流程中让 agent 控制屏幕
- 为纯文本模型提供无障碍树式的屏幕观察能力

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: 面向 DeepSeek Harness 的原生桌面控制插件（Windows 优先）：无障碍树与像素提示让纯文本模型也能“看”，窗口级点击与输入让模型“动”，审批、新鲜度与进程身份校验守在中间。
> L34: > **与官方 CUA 的关系**：官方 `@deepseek-ai/dsh-cua-bundle` 随 CLI 安装，已覆盖 UIA 树、窗口截图、点击/输入/滚动、应用启动与授权。`dsh-click` 与它功能面高度重叠，保
> L42: `dsh-click` 给模型一条完整的「观察 → 行动」通道：先用 `screen_read` 读窗口的无障碍树（元素 id、类型、名称、矩形、支持的模式）与像素位置提示，或用 `screen_shot` 截一张图；再用 `cl

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-click 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-25", "2026-12-03", "2026-12-19"]
    y-axis "stars" 25 --> 30
    line [26, 27, 28, 29, 29]
```

2026-11-20 26 → 2026-12-19 29（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `2ed229dc94b2` · [字段定义](../../DATASET.md)*
