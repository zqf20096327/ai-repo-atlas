# Javis603/token-monitor

⭐ 4,375 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/Javis603/token-monitor) · [官网](http://javis-ai.com/token-monitor/) · 个人维护

**监控 56+ AI 编码工具 token 用量与额度的多设备桌面应用**

本地优先的桌面应用，读取 Claude Code、Codex、Cursor 等工具在本机的会话日志与转录文件，汇总 token 用量、费用（多币种、汇率每日更新）、各提供商的额度窗口与账户余额，并支持多设备间通过 SSE/Cloudflare Worker/iCloud 实时同步。展示面覆盖主窗口、MacBook 刘海面板、菜单栏/托盘、屏幕边缘停靠条、悬浮气泡、原生 macOS 桌面小组件及 iOS 小组件，另带 npm CLI 与无桌面头的 agent。会话内容仅在本机读取，不上传。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取各 AI 工具本地日志，秒级更新 token 用量与生成速率（tok/s）
- 多账户额度检测：会话/日/周/账单窗口及预付余额类账户
- 多设备实时同步，hub 支持 Node CLI、Cloudflare Worker、iCloud Drive
- 用量仪表盘含 3D 天际线、热力图、按工具/模型/项目/设备拆分与 CSV/JSON 导出

## 适用场景

- 多台机器上统一查看各 AI 编码工具的 token 消耗与额度余量
- 追踪团队或个人多个订阅账户的费用与续费周期
- 长期归档被工具自动清理的会话用量历史
- 在刘海、菜单栏或屏幕边缘随时查看当前额度状态

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L21: A desktop app that shows live token usage and AI Tool Limits across 56+ AI coding tools — Claude Code, Codex, Curso
> L127: Most usage monitors are useful on the machine they run on. Token Monitor is built for multi-device work: each devi

## 星数曲线

```mermaid
xychart-beta
    title "Javis603/token-monitor 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 3646 --> 4441
    line [3712, 3724, 3741, 3751, 3763, 3784, 3808, 3832, 3879, 3922, 3941, 3963, 3988, 4029, 4061, 4088, 4106, 4131, 4149, 4180, 4244, 4272, 4287, 4315, 4338, 4375]
```

2026-11-17 3,712 → 2026-12-16 4,375（+663）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `d03fc2e64c6a` · [字段定义](../../DATASET.md)*
