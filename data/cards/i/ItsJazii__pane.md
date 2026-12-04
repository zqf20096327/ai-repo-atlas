# ItsJazii/pane

⭐ 96 · Rust · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/ItsJazii/pane) · [官网](https://trypane.xyz) · 个人维护 · 中文 README

**在 Windows 托盘汇总各 AI 订阅用量与花费的追踪工具**

Pane 是 OpenUsage 的 Windows 移植版，以系统托盘应用形式聚合多个 AI 订阅工具的用量与花费。机制：读取本地 CLI/编辑器的登录凭据文件或用户粘贴的 API key，定时调用各厂商的用量 API 刷新额度卡片；扫描本地请求日志按实时模型价格计算花费；按重置窗口做消耗速率投影并给出颜色预警与 Windows 通知。Tauri v2 构建，数据全程留在本机，无账号。支持 25 个提供商、Claude/Codex 多账户、三语界面与签名自动更新。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取本地凭据文件与 CLI 日志，聚合 25 个 AI 订阅/服务的用量与花费
- 按消耗速率做重置窗口投影，超额前发出颜色预警与 Windows 通知
- 多账户支持：通过 CLAUDE_CONFIG_DIR / CODEX_HOME 分目录展示每账户独立卡片
- 数据全程本地处理，无账号；自动更新签名校验

## 适用场景

- 同时使用多个 AI 编码订阅时统一查看剩余额度与重置时间
- 追踪每日/30 天本地请求花费与逐模型分解
- 在额度耗尽前根据消耗速率收到预警

## 场景标签

 · 领域:开发者工具/AI 用量监控

## 证据(README 行号)

> L5: **Pane tracker: all your AI plans and subscriptions in one Windows tray.**
> L11: Pane is the OpenUsage port for Windows: a free
> L100: Pane is a small Tauri v2 app: a Rust core doing the data work, a vanilla

## 星数曲线

```mermaid
xychart-beta
    title "ItsJazii/pane 星数(近 12 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-20", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 80 --> 97
    line [83, 81, 87, 88, 89, 91, 93, 92, 93, 94, 96, 96]
```

2026-11-01 83 → 2026-12-04 96（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `a85fdcedd041` · [字段定义](../../DATASET.md)*
