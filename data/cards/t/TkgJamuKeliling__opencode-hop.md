# TkgJamuKeliling/opencode-hop

⭐ 255 · Shell · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/TkgJamuKeliling/opencode-hop) · 个人维护

**自建免费账号池的 opencode 构建：无需自备 key 跑 TUI 编码助手**

在 opencode（AI 编码 TUI）之上构建的非官方版本：首次运行自动准备免费账号并在后台持续补充，请求按池中 key 轮换，被拒绝时经住宅连接池换网络重发同一请求。在上游 TUI 基础上增加 /combo 多模型轮换组合、Caveman/Ponytail 回复与代码风格、RTK 命令输出压缩三组工具。需 Node.js 20+ 供账号助手使用，通过安装脚本或手动下载二进制文件安装，支持 macOS/Linux/Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动准备免费账号池并按请求轮换 key，无需用户自备账号
- 被整网拒绝时换新网络重发同一请求并记录日志
- /combo 多模型轮换，成员失败自动切换下一个
- RTK 在模型读取前压缩 shell 输出以减少 token

## 适用场景

- 不想注册或粘贴 API key 就使用 opencode TUI
- 免费额度耗尽时希望请求自动换网重试
- 多个免费模型间轮换避免单一模型宕机中断回合

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L4: moving. It prepares a free account for you on first run and then keeps working from a pool of them,
> L30: - Its free models appear in the model picker with a `TH-` prefix, and one of them is selected for you
> L50:  Node.js 20 or newer, used by the account helper on the first run — if it is missing, the setup screen

## 星数曲线

```mermaid
xychart-beta
    title "TkgJamuKeliling/opencode-hop 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 95 --> 267
    line [109, 120, 122, 123, 125, 187, 215, 219, 222, 223, 232, 253]
```

2026-12-03 109 → 2026-12-16 253（+144）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `5c65168278bf` · [字段定义](../../DATASET.md)*
