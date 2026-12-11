# TkgJamuKeliling/opencode-hop

⭐ 215 · Shell · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/TkgJamuKeliling/opencode-hop) · 个人维护

**自备免费账号池的 opencode 非官方构建，无需自带 key**

基于 opencode 的非官方构建：首次运行自动准备免费账号并在后台持续扩充账号池，按请求轮换使用免费 key；网络被拒时自动换新地址重发同一请求并在页脚提示。保留原 opencode TUI，另增加模型组合（/combo 轮换多模型并在失败时回退）、回复与代码风格开关、shell 输出压缩（RTK）节省 token。依赖 Node.js 20+，提供 macOS/Linux/Windows 安装脚本与手动二进制安装。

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

- 免费账号池自动准备与按请求轮换，无需自带 key
- /combo 模型组合按回合轮换并在失败时回退下一成员
- RTK 过滤器压缩 shell 输出以减少 token
- 被拒时自动切换新地址重发请求，过程记录到日志

## 适用场景

- 想使用 opencode TUI 但不想自己注册账号或粘贴 key
- 在免费额度限制下让请求自动换 key/换网络继续
- 用模型组合降低单一模型不可用导致中断的风险

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: An unofficial opencode build that keeps a free-tier turn
> L18: - You run `opencode-hop` and get the usual opencode TUI, with your own settings and folders.
> L31: - **Model combos.** `/combo` names a set of models, from any providers. Pick the combo in the model

## 星数曲线

```mermaid
xychart-beta
    title "TkgJamuKeliling/opencode-hop 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 99 --> 225
    line [109, 120, 122, 123, 125, 187, 215, 215]
```

2026-12-03 109 → 2026-12-11 215（+106）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `de66a9a6fd04` · [字段定义](../../DATASET.md)*
