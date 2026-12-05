# TkgJamuKeliling/opencode-hop

⭐ 122 · Shell · NOASSERTION · 推送 2026-12-02 · [GitHub](https://github.com/TkgJamuKeliling/opencode-hop) · 个人维护

**opencode 的非官方构建：自备免费账号池轮换，无需自带 key**

基于 opencode 项目的非官方构建（非 fork，上游为 anomalyco/opencode），在原 TUI 基础上加入账号池机制：首次运行自动准备免费账号并在后台持续补充，请求按轮换取 key，临时耗尽的 key 被跳过；网络不佳时自动重连并重发同一请求，过程写入日志。免费模型以 TH- 前缀出现在模型选择器中。用户提供 Node.js 20+，通过安装脚本或手动下载二进制安装，支持 macOS/Linux/Windows 多架构。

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

- 首次运行自动准备免费账号并后台持续补充账号池
- 请求按轮换取 key，耗尽的 key 自动跳过
- 全网络不佳时自动重连并重发请求，写入 warp.log
- 提供 TUI 与一次性命令两种运行方式

## 适用场景

- 不想注册或提供 API key 就使用 opencode TUI
- 免费额度不稳定时让请求自动切换账号继续
- 用一行命令快速向仓库提问（one-shot 模式）

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: All credit for the editor, the TUI and the whole foundation goes to the opencode project —
> L13: - You run `opencode-hop` and get the usual opencode TUI, with your own settings and folders.
> L16: - Requests go out on a free key taken in turn from that pool, so a key that temporarily runs out is

## 星数曲线

```mermaid
xychart-beta
    title "TkgJamuKeliling/opencode-hop 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 108 --> 123
    line [109, 120, 122]
```

2026-12-03 109 → 2026-12-05 122（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `19bb60b75e82` · [字段定义](../../DATASET.md)*
