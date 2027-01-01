# vertopolkaLF/codex-minibar

⭐ 63 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/vertopolkaLF/codex-minibar) · [官网](https://vertopolkalf.ru/codex-minibar/) · 个人维护

**Windows/Linux 托盘工具：免登录监控 AI 订阅额度与重置时间**

用 Rust 编写的系统托盘应用，读取本地已认证的各家 AI 服务会话，把订阅额度、五小时/每周窗口、积分与重置倒计时集中显示在托盘弹窗与任务栏小组件中。支持每家服务独立启用、多账号添加、额度通知、用量与费用本地图表、10 种界面语言，以及输出 JSON/Waybar/Polybar 格式的状态命令。前提是本机已安装并登录对应服务的客户端/CLI 或持有 API key；数据保留在本地。声明为独立项目，与 OpenAI 无关联。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 弹窗集中显示约 20 家服务的订阅额度、重置倒计时与用量节奏
- 读取本地已认证会话或 API key，不复制凭据到普通设置文件
- 本地用量历史扫描生成费用/令牌图表与按模型细分
- 托盘图标与任务栏小组件可配置，支持多账号合并显示

## 适用场景

- 同时订阅多个 AI 编程服务时在一处查看各账户剩余额度
- 额度临近用尽或重置时收到通知
- 在状态栏/脚本中展示当前额度信息

## 场景标签

 · 领域:开发者工具/AI 用量监控

## 证据(README 行号)

> L5:  Free, open-source Windows and Linux tray companion for AI subscription usage limits with configurable tray widgets,
> L20: Codex Minibar reads quota data from locally authenticated provider sessions and keeps subscription limits and reset
> L22: > Codex Minibar is an independent project. It is not affiliated with, endorsed by, or sponsored by OpenAI.

## 星数曲线

```mermaid
xychart-beta
    title "vertopolkaLF/codex-minibar 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 54 --> 64
    line [56, 55, 56, 57, 58, 59, 60, 61, 63, 63]
```

2026-12-03 56 → 2027-01-01 63（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `be1572a18c6b` · [字段定义](../../DATASET.md)*
