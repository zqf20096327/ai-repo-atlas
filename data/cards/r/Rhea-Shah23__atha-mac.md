# Rhea-Shah23/atha-mac

⭐ 4 · Swift · 推送 2026-12-14 · [GitHub](https://github.com/Rhea-Shah23/atha-mac) · 个人维护

**macOS 菜单栏通知过滤器：按当前专注状态决定打扰或延迟**

一个 macOS 14+ 菜单栏应用，读取通知横幅并结合设备信号（前台应用、浏览器标签域名、打字节奏、会议、日历）计算 0-1 专注分，按阈值决定通知立即显示或收入摘要。默认用本地 Ollama 模型（llama3.2:3b）做重要性评分，可切换 Anthropic API。内置 Shadow 模式先记录不打断、2 秒内无决策即放行、无日志存储通知文本等机制。需 Xcode 工具链与 Homebrew，通过脚本构建，尚无许可证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于前台应用、打字节奏、会议等信号生成专注分与状态，阈值随专注程度升高
- Shadow 模式先行：先决策记录不隐藏，可复核并反馈训练阈值建议
- 2FA 验证码、来电、日历事件、VIP 与关键词始终显示；出错即放行
- 通知文本本地存储 7 天，不留存 URL 与按键内容

## 适用场景

- 专注编码时把低优先级通知收进摘要，午饭时统一查看
- 会议或屏幕共享期间屏蔽干扰但保留验证码与来电
- 先用 Shadow 模式观察一周过滤准确率再启用拦截

## 场景标签

 · 领域:效率工具/macOS 桌面应用

## 证据(README 行号)

> L11: Atha is a macOS menu bar app that reads your notification banners, works out what you are doing right now, and
> L124: 6. Otherwise a local model rates importance from 0 to 10, and Atha compares it to the threshold for your

## 星数曲线

```mermaid
xychart-beta
    title "Rhea-Shah23/atha-mac 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-24"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-16 4 → 2026-12-24 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `9bde247aa28d` · [字段定义](../../DATASET.md)*
