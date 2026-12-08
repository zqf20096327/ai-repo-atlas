# TkgJamuKeliling/opencode-hop

⭐ 187 · Shell · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/TkgJamuKeliling/opencode-hop) · 个人维护

**免配置免费账号池的非官方 opencode 构建，开箱即用**

在 opencode 之上的构建版本：首次运行自动准备免费账号并持续在后台补充，请求按账号池轮换发出，用尽的 key 被跳过；整个网络不可用时自动换地址重连并继续同一请求，过程记录到日志。免费模型以 `TH-` 前缀出现在模型选择器中。使用方无需注册或粘贴 key，机器侧唯一依赖是 Node.js 20+（供账号助手使用）。提供 macOS/Linux/Windows 安装脚本与手动安装二进制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 首次运行自动准备免费账号，后台持续补充账号池
- 请求按池内 key 轮换，用尽即静默跳过
- 网络异常时自动换地址重连并重放请求，日志另行记录
- 支持 TUI 与一次性 `run` 命令两种使用方式

## 适用场景

- 不想自行注册或配置 API key 直接使用 opencode TUI
- 免费额度频繁受限时保持编码会话连续
- 用一行命令对仓库做一次性解释/提问

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: All credit for the editor, the TUI and the whole foundation goes to the opencode project —
> L8: <https://github.com/anomalyco/opencode>. This is a build on top of it, not a fork of its authors;
> L15: - You run `opencode-hop` and get the usual opencode TUI, with your own settings and folders.

## 星数曲线

```mermaid
xychart-beta
    title "TkgJamuKeliling/opencode-hop 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 108 --> 126
    line [109, 120, 122, 123, 125, 125]
```

2026-12-03 109 → 2026-12-08 125（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `671113e4a1b5` · [字段定义](../../DATASET.md)*
